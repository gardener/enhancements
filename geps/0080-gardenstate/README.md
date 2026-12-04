# GEP-0080: Introduce `GardenState` resource for `Garden` restoration

## Summary

Disaster recovery for Gardener landscapes currently involves many manual steps, distributed separate backup contents, and little automation assistance from the platform itself.
This proposal introduces `GardenState`, a state payload stored in a native Kubernetes `v1.Secret`, to automate Garden restoration into a replacement runtime cluster.
It bundles the `Garden`, persisted secrets, operator `Extension` definitions, and extension controller state. The virtual Garden's etcd backup remains separate.

## Motivation

Recovery currently requires manually identifying resources and restoring them in the correct order, including status needed to preserve credentials and encryption keys.
`GardenState` replaces this resource inventory with one backup artifact and moves restoration ordering and HA etcd bootstrap into testable operator code.
External backup tooling and storage remain the landscape operator's choice.

### Goals

- Reduce the manual resource and status restoration steps to applying the `GardenState` `Secret` and starting the `gardener-operator`, once the recovery prerequisites are met.
- Bundle runtime restoration inputs in one well-known backup artifact, alongside the separate virtual Garden etcd backup.
- Provide an automated end-to-end test that validates the `GardenState` restoration path on every relevant change, creating ongoing confidence in the procedure.

### Non-Goals

- Automating backup scheduling or off-cluster storage of the `GardenState` `Secret`. This remains the responsibility of the landscape operator.
- Replacing the virtual Garden etcd backup or embedding its contents in `GardenState`.
- Provisioning the replacement runtime cluster or fencing actors in the previous runtime cluster.
- Capturing provider-internal state that is not exposed through the supported extension resources' `.status.state` or `.status.resources`, or through persisted secrets.

## Proposal

The `gardener-operator` updates `GardenState` after each successful `Garden` reconciliation.
At startup, a bootstrapper restores its contents when no `Garden` exists, then hands off to the regular reconciler with operation type `Restore`.
An interrupted bootstrap must be resumed before reconciliation is allowed.

### Notes/Constraints/Caveats

- Apply the state Secret before operator startup; applying it later requires a restart. Its namespace must exist, and operator installation must supply the `Garden` and operator `Extension` CRDs before bootstrap.
- Recovery requires a usable etcd backup and valid external-resource credentials, including backup storage and DNS. Required secrets not captured by the collection rules must be supplied separately.
- Disable or fence actors in the previous runtime cluster to prevent competing updates. Preserve a copy of the etcd backup before recovery.
- Use the same Gardener version as the source landscape and adjust runtime-specific settings, such as changed network CIDRs, in the saved `Garden` spec where necessary.

### Risks and Mitigations

- Collection is not atomic across resources or with etcd. The recovery point depends on reconciliation and external backup frequency; saved encryption keys and rotation status must match the etcd backup. Take a fresh backup before planned maintenance.
- Missing secret labels or unexposed provider state can leave recovery inputs incomplete. Verify required dependencies and provider coverage through restoration tests.
- Deleting a `Garden` while retaining its state Secret can trigger restoration on restart. Intentional teardown must account for removal of the state Secret.
- The payload contains credentials and encryption keys. Restrict access through RBAC, configure Secret encryption at rest, and protect external backups independently.

## Design Details

### Storage and Snapshot Contents

The native `Secret` is named `garden-state`, stored in the runtime cluster's `garden` namespace, and labeled `gardener.cloud/purpose=garden-state`.
Its `state.br` data key holds Brotli-compressed JSON, not a separately served API resource.
The compressed payload must fit Kubernetes' 1 MiB Secret data limit; oversized payloads and failed writes must return an error, leaving the previous snapshot intact. Synchronization is retried; splitting across Secrets is outside this proposal.

After successful reconciliation, the operator collects:

- **`Garden`:** Name, labels, annotations, original UID, spec, and status excluding conditions. This includes credential-rotation and encryption-at-rest status.
- **Secrets:** Secrets labeled `persist=true` in the runtime cluster's `garden` namespace, preserving names, labels, data, type, and immutability. Referenced dependencies are not automatically discovered by this label-based collection.
- **Operator `Extension` definitions:** Name, labels, annotations, and spec of non-deleting `operator.gardener.cloud` `Extension` resources. Lifecycle metadata and status are omitted; their controllers recompute installation conditions.
- **Extension controller state:** `.status.state`, `.status.resources`, and referenced resource contents for non-deleting `extensions.gardener.cloud` `BackupEntry`, `DNSRecord`, and `Extension` resources in the `garden` namespace. Entries without state or references are omitted. This collection is independent of `persist=true`.

Suggested `GardenState` struct:

```golang
// GardenState describes the state stored as Brotli-compressed JSON in a Secret.
type GardenState struct {
	metav1.TypeMeta `json:",inline"`
	// Standard object metadata.
	metav1.ObjectMeta `json:"metadata,omitempty"`

	// Gardener holds the data required to restore resources deployed by the garden operator.
	// +optional
	Gardener []gardencorev1beta1.GardenerResourceData `json:"gardener,omitempty"`
	// Garden holds the garden resource state needed for restore.
	Garden GardenStateGarden `json:"garden,omitempty"`
	// OperatorExtensions holds the definitions needed to reinstall extension controllers.
	// +optional
	OperatorExtensions []GardenStateExtension `json:"operatorExtensions,omitempty"`
	// Extensions holds the state of custom resources reconciled by extension controllers in the runtime cluster.
	// +optional
	Extensions []gardencorev1beta1.ExtensionResourceState `json:"extensions,omitempty"`
	// Resources holds the data of resources referred to by extension controller states.
	// +optional
	Resources []gardencorev1beta1.ResourceData `json:"resources,omitempty"`
}

// GardenStateGarden contains the Garden resource data persisted in a GardenState.
// Only metadata needed for restoration is retained.
type GardenStateGarden struct {
	// Name is the name of the Garden resource.
	Name string `json:"name"`
	// Labels are the labels of the Garden resource.
	// +optional
	Labels map[string]string `json:"labels,omitempty"`
	// Annotations are the annotations of the Garden resource.
	// +optional
	Annotations map[string]string `json:"annotations,omitempty"`
	// UID is the UID of the Garden resource. It is needed during restore to preserve the etcd
	// backup bucket name which defaults to "garden-<UID>".
	// +optional
	UID string `json:"uid,omitempty"`
	// Spec is the spec of the Garden resource.
	Spec GardenSpec `json:"spec"`
	// Status is the status of the Garden resource, excluding conditions.
	// +optional
	Status GardenStatus `json:"status,omitempty"`
}

// GardenStateExtension contains an operator Extension definition without status or lifecycle metadata.
type GardenStateExtension struct {
	// Name is the name of the Extension resource.
	Name string `json:"name"`
	// Labels are the labels of the Extension resource.
	// +optional
	Labels map[string]string `json:"labels,omitempty"`
	// Annotations are the annotations of the Extension resource.
	// +optional
	Annotations map[string]string `json:"annotations,omitempty"`
	// Spec contains the spec of the Extension resource.
	Spec ExtensionSpec `json:"spec"`
}
```

### Startup Bootstrap and Reconciliation Handoff

Applying state and starting the operator constitute the administrator's recovery request; no additional annotation is required.
Without state, startup continues normally. An existing `Garden` prevents a new bootstrap, but an interrupted bootstrap belonging to it must be resumed.
The bootstrapper reads the state Secret by its well-known name.

The bootstrapper performs the following steps before allowing Garden reconciliation:

1. Validate the payload and establish durable bootstrap progress and ownership.
2. Restore secrets and operator `Extension` definitions; these definitions allow runtime extension controllers to be reinstalled.
3. Create the `Garden` from saved metadata and spec with reconciliation held back. It receives a new UID; explicitly preserve the old backup bucket name if it was derived from the original UID.
4. Patch saved status through the status subresource, clearing conditions and setting `.status.lastOperation` to type `Restore` and state `Pending`.
5. Record bootstrap completion and release the reconciliation gate.

Creation and status patching require separate API requests. Bootstrap must therefore be serialized across replicas, persist enough progress to resume after interruption, and prevent reconciliation until secrets and status are restored.
Retries must not silently overwrite conflicting resources. The coordination mechanism will be validated through interruption and concurrent-startup tests.

### Bootstrap Readiness

Adding a pod readiness gate such as `operator.gardener.cloud/bootstrapped` could make bootstrap completion observable to deployment tooling and dependent components.
For example, Flux configured to wait for operator readiness could use it to defer applying dependent resources until bootstrap completes.
The operator would set the condition to `True` after bootstrap, including when no restoration is needed; normal readiness checks would still apply.
This signals initial bootstrap completion, not completed Garden restoration.

### Restore-Aware Garden Reconciliation

The reconciler retains `Restore` across failed attempts until success. Normal deployment is reused with these changes:

1. Read `GardenState` and restore main etcd `BackupEntry` state and referenced resources, using the preserved backup bucket identity.
2. Deploy main and events etcd with one replica; main etcd restores data from its separate backup.
3. Use component restoration operations for DNS records and extensions at their lifecycle points before and after kube-apiserver deployment.
4. Wait for etcd and bring up the Kubernetes and Gardener API servers with restored credentials and encryption configuration.
5. Once etcd and both API servers are ready, scale both etcds to the desired replica count and wait for readiness.
6. Complete reconciliation, mark success, and write a fresh `GardenState`.

Single-replica bootstrap avoids independently restoring several HA members but temporarily reduces redundancy. Additional members join and synchronize during scale-up.

### Validation

Tests must cover payload round-trips and limits, normal startup, complete resource and status restoration, and interruption/concurrency during bootstrap.
An end-to-end test must restore into a replacement runtime cluster from an etcd backup, verify pre-disaster data and credentials, and exercise HA scale-up and credential-rotation states.
Provider-specific validation is required before claiming coverage.

## Drawbacks

- A single `Secret` imposes a hard size limit even with compression. Large state payloads require a future storage design if they cannot fit within that limit.
- Bootstrap adds startup complexity; regressions can affect normal startup as well as recovery.
- Startup-only restoration requires ordering the state application before operator startup, or restarting the operator after applying the state.
- Snapshot freshness is coupled to reconciliation frequency and external backup frequency, without atomicity with the etcd backup.

## Alternatives

### Restoration Trigger

| Approach | Administrator workflow | Tradeoff |
| --- | --- | --- |
| 1. Create `Garden` before state | Create a paused `Garden` using a `wait-for-state` operation, apply state, then request `restore`. | Requires several ordered actions and correct annotations; the separately supplied `Garden` may drift from the saved state. |
| 2. Create `Garden` after state with explicit restore intent | Install the operator, apply state, then create `Garden` with a `restore` operation. | Explicit intent, but still requires a separately supplied `Garden` and correct annotation. |
| 3. Infer restoration on `Garden` creation | Install the operator, apply state, then create `Garden`; the reconciler detects existing state and restores. | Fewer annotations, but implicit behavior and possible drift between the supplied `Garden` and saved state. |
| 4. Annotate `GardenState` to request restoration | Install the operator, apply state, then annotate the Secret to request restoration. | Explicit intent and no startup ordering constraint, but requires an additional controller and action. |
| 5. Restore automatically when `GardenState` appears | Install the operator, then apply state; a controller creates and restores the embedded `Garden`. | No startup ordering constraint, but introduces a continuously active restoration trigger and an additional controller. |
| 6. Restore during operator startup | Apply state, then start the operator; bootstrap restores the embedded `Garden` when none exists. | Minimal recovery actions and no separate `Garden` manifest, but requires startup ordering and a safe, resumable bootstrap. |

Option 6 is chosen for minimal recovery actions, a `Garden` restored from the same snapshot as its dependencies, and no continuously active restoration controller.
It trades startup ordering and bootstrap coordination for fewer manual steps.
Options 1 through 3 need not embed the `Garden`, but require independently supplied compatible configuration; options 4 and 5 retain the embedded `Garden` and add a controller.

### State Storage and Backup

- **Dedicated CRD:** Offers API/schema validation but must be installed before applying state. There is no inherent circular dependency if installation tooling supplies it. A `Secret` is preferred for sensitive data, configured Secret encryption at rest, and pre-CRD application.
- **Documentation only:** Less implementation effort, but retains manual restoration ordering and status patching instead of testing these in code.
- **Direct object-store backup:** Couples recovery to storage clients, credentials, and encryption handling. External backup tooling keeps these choices with landscape operators.
- **Generic resource backup:** Can back up `GardenState`, but does not replace restoration-specific ordering, status initialization, extension recovery, and HA etcd bootstrap.
