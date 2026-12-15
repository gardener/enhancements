# GEP-0080: Introduce `GardenState` resource for `Garden` restoration

## Summary

Disaster recovery for Gardener landscapes currently involves many manual steps, distributed backup contents, and little automation assistance from the platform itself.
This proposal introduces `GardenState`, a snapshot stored in native Kubernetes `Secret`s, to automate Garden restoration into a replacement runtime cluster.
It bundles the `Garden`, `persist=true`-labeled `Secret`s, operator `Extension` definitions, and extension controller state. The virtual Garden's etcd backup remains separate.

## Motivation

Recovery currently requires manually identifying resources and restoring them in the correct order, including resource `.status` subresources needed to preserve credentials and encryption keys.
`GardenState` replaces this resource inventory with one labeled backup set and moves restoration ordering and HA etcd bootstrap into testable operator code.
External backup tooling and storage remain the landscape operator's choice.

### Goals

- Reduce manual resource and status restoration to applying the `GardenState` `Secret`s and starting the `gardener-operator`, once recovery prerequisites are met.
- Bundle runtime restoration inputs in one well-known backup set, alongside the separate virtual Garden etcd backup.
- Provide an automated end-to-end test that validates the `GardenState` restoration path on every relevant change, creating ongoing confidence in the procedure.

### Non-Goals

- Automating backup scheduling or off-cluster storage of `GardenState`. This remains the responsibility of the landscape operator.
- Replacing the virtual Garden etcd backup or embedding its contents in `GardenState`.
- Provisioning the replacement runtime cluster or fencing actors in the previous runtime cluster.
- Capturing provider-internal state that is not exposed through the supported extension resources' `.status.state` or `.status.resources`, or through `persist=true`-labeled `Secret`s.

## Proposal

The `gardener-operator` maintains `GardenState` through a dedicated snapshot controller, independently of Garden reconciliation.
It collects after successful `Garden` reconciliation, on operator `Extension` changes, and periodically.
At startup, a bootstrapper restores its contents when no `Garden` exists, then hands off to the regular reconciler with operation type `Restore`.
An interrupted bootstrap must be resumed before reconciliation is allowed.

### Notes/Constraints/Caveats

- The landscape operator must apply all `GardenState` `Secret`s before `gardener-operator` startup; applying them later requires a restart. Their namespace must exist, and operator installation must supply the `Garden` and operator `Extension` CRDs before bootstrap.
- Recovery requires a usable etcd backup and valid backup-storage and DNS credentials. Supply user-managed dependencies separately, including referenced `Secret`s, `ConfigMap`s, and `ServiceAccountExternalIdentity`s. For the latter, configure provider trust for the replacement runtime cluster's issuer (see [gardener/gardener#16544](https://github.com/gardener/gardener/pull/16544)).
- The landscape operator must disable or fence actors in the previous runtime cluster to prevent competing updates and preserve a copy of the etcd backup before recovery.
- The landscape operator must use the same Gardener version as the source landscape and adjust runtime-specific settings, such as changed network CIDRs, in the saved `Garden` spec in `garden.yaml` where necessary.

### Risks and Mitigations

- Collection is not atomic across resources or with etcd. The recovery point depends on synchronization and external backup frequency; saved encryption keys and rotation status must match the etcd backup. Take a fresh backup before planned maintenance.
- Missing secret labels or unexposed provider state can leave recovery inputs incomplete. Gardener and extension maintainers must validate collection and restoration through automated tests; landscape operators should run periodic disaster-recovery drills for their configuration.
- Successful `Garden` deletion also deletes its `GardenState` `Secret`s. Recovery from accidental deletion requires an external backup.
- The payload contains credentials and encryption keys. Restrict access through RBAC, configure Secret encryption at rest, and protect external backups independently.

## Design Details

### Storage and Snapshot Contents

`GardenState` consists of four `Secret`s in the runtime cluster's `garden` namespace, labeled `gardener.cloud/purpose=garden-state`:

| Secret | Data key | Payload |
| --- | --- | --- |
| `garden-state-garden` | `garden.yaml` | `operatorv1alpha1.Garden`, uncompressed |
| `garden-state-secrets` | `secrets.yaml.br` | `corev1.SecretList`, Brotli-compressed |
| `garden-state-extensions` | `extensions.yaml.br` | `operatorv1alpha1.ExtensionList`, Brotli-compressed |
| `garden-state-extension-states` | `extension-states.yaml.br` | Extension state and referenced resources, Brotli-compressed |

All payloads use YAML. The label selects the complete set for backup and deletion; each Secret has its own 1 MiB data limit.
The landscape operator can edit the saved Garden spec by decoding and replacing `garden.yaml`, without decompressing other payloads.

Collection includes:

- **`Garden`:** The existing API type, including spec, status, and original UID; omit conditions.
- **Secrets:** `persist=true`-labeled Secrets in the `garden` namespace, retaining names, labels, annotations, data, type, and immutability. User-managed Garden references are supplied separately, not inferred from this label.
- **Operator `Extension`s:** Non-deleting definitions using the existing API type, retaining names, labels, annotations, and spec. Omit status and lifecycle metadata.
- **Extension controller state:** `.status.state`, `.status.resources`, and referenced resource contents for non-deleting `extensions.gardener.cloud` `BackupEntry`, `DNSRecord`, and `Extension` resources in the `garden` namespace. Entries without state or references are omitted; collection is independent of `persist=true`.

Prune resource versions, managed fields, timestamps, finalizers, and owner references from saved objects. Retain names, labels, and annotations; only the saved Garden retains its original UID for backup identity.

Only the extension-state payload needs a new wrapper; it is not a served API resource:

```golang
type ExtensionStateData struct {
	ExtensionStates     []gardencorev1beta1.ExtensionResourceState `json:"extensionStates,omitempty"`
	ReferencedResources []gardencorev1beta1.ResourceData           `json:"referencedResources,omitempty"`
}
```

Each Secret carries the same format version and snapshot ID in annotations, including when its payload is empty.
Collection and size validation finish before any writes. Writes are not atomic across Secrets: failed writes are retried, and backup tooling and bootstrap must reject incomplete or mixed snapshot IDs.
Backup tooling must retain the previous complete external backup until a new complete set is validated.
Oversized payloads leave the previous set unchanged and report the offending data kind and size. Per-kind splitting increases headroom but does not eliminate size limits.

### Snapshot Synchronization

A `garden-state` controller watches successful Garden reconciliations and operator Extension creation, deletion, and spec changes, including deployment configuration.
It also performs periodic synchronization to capture secret and extension-state changes without forcing Garden reconciliation.
Collection is serialized and skipped while the Garden is deleting, reconciling, or restoring; skipped work is retried. Snapshot writes and deletion cleanup must be coordinated so no in-flight write recreates deleted snapshots.
`OperatorConfiguration.controllers.gardenState` configures its sync period and enables or disables snapshot persistence. Disabling persistence leaves existing snapshots untouched and does not disable restoration.
Synchronization failures are reported and retried independently of Garden reconciliation.

### Garden Deletion

The operator retains the last `GardenState` snapshot while deleting Garden components and does not synchronize new snapshots for a deleting `Garden`.
After component cleanup succeeds, it deletes the labeled Secrets and confirms their absence before removing the existing Garden finalizer. Failed Secret deletion is retried and blocks finalizer removal.
This prevents a completed deletion from triggering restoration on operator restart. External backups remain the safeguard against accidental deletion.
Owner references are avoided: saved references to the old Garden UID could garbage-collect recovery inputs in a replacement cluster, and asynchronous cleanup could race startup restoration.

### Startup Bootstrap and Reconciliation Handoff

Applying the `GardenState` `Secret`s and starting the operator constitute the administrator's recovery request; no additional annotation is required.
Without `GardenState`, startup continues normally. An existing `Garden` prevents a new bootstrap, but an interrupted bootstrap belonging to it must be resumed.
The bootstrapper reads the four Secrets by their well-known names and validates their purpose label, format version, and shared snapshot ID.

Run bootstrap through the existing `controllerutils.ControlledRunner`, after leader election and before registering controllers.
This serializes bootstrap across operator replicas and prevents reconciliation until restoration inputs and Garden status are ready.
Webhook serving must remain available; bootstrap does not add a pod readiness gate.

The bootstrapper performs the following steps before allowing Garden reconciliation:

1. Validate the complete snapshot before restoring any resources.
2. Restore secrets and operator `Extension` definitions; these definitions allow runtime extension controllers to be reinstalled.
3. Create the `Garden` from saved metadata and spec, removing its old UID and lifecycle metadata. If `.spec.virtualCluster.etcd.main.backup.bucketName` was unset, set it to `garden-<saved-UID>` before creation. Add `operator.gardener.cloud/restore-bootstrapping=<snapshot-ID>` to identify an interrupted bootstrap.
4. Patch saved status through the status subresource, clearing conditions and setting `.status.lastOperation` to type `Restore` and state `Pending`.
5. Remove the bootstrap annotation, then allow controller registration.

Creation and status patching require separate API requests. On restart or leader failover, resume bootstrap only for a Garden carrying the matching snapshot annotation; otherwise, leave an existing Garden untouched.
Retries accept identical restored secrets and Extension definitions but fail on conflicting contents. Interrupted status restoration is repeated before removing the annotation.
External deployment tooling must not create a competing Garden during recovery; pod readiness is not a restoration-completion signal.

### Restore-Aware Garden Reconciliation

The reconciler retains `Restore` across failed attempts until success. Normal deployment is reused with these changes:

1. Read `GardenState` and restore main etcd `BackupEntry` state and referenced resources, using the preserved backup bucket identity.
2. Follow HA Shoot restoration: deploy main and events etcd with one replica while main etcd requires restoration; main etcd restores data from its separate backup. On retries, do not scale down an already restored main etcd at the configured replica count.
3. Use component restoration operations for DNS records and extensions at their lifecycle points before and after kube-apiserver deployment.
4. Wait for etcd and bring up kube-apiserver with restored credentials and encryption configuration.
5. Once kube-apiserver is ready, scale both etcds to the configured replica count and wait for readiness, matching the HA Shoot flow.
6. Bring up gardener-apiserver and remaining components, complete reconciliation, and trigger a fresh snapshot.

Single-replica bootstrap avoids independently restoring several HA members but temporarily reduces redundancy. Additional members join and synchronize during scale-up.

### Validation

Tests must cover per-kind payload round-trips and size limits, incomplete or mixed snapshots, edits to the saved Garden spec, normal startup, complete resource and status restoration, and interruption/leader failover during bootstrap.
Controller tests must cover Extension deployment changes, periodic collection, disabled persistence, and write failures without blocking Garden reconciliation.
Deletion tests must verify snapshot retention during failed component cleanup, retries on Secret deletion failure, and no restoration after completed Garden deletion.
An end-to-end test must restore into a replacement runtime cluster from an etcd backup, verify pre-disaster data and credentials, and exercise HA scale-up and credential-rotation states.
Gardener and extension maintainers are responsible for automated collection and restoration tests, including provider-specific validation before claiming coverage. Landscape operators are not required to restore after every update; periodic drills validate their landscape configuration and separately supplied dependencies.

## Drawbacks

- Each data kind remains bounded by Kubernetes' 1 MiB Secret limit, even with compression. Oversized kinds require reduced payloads or disabled persistence with an alternative backup procedure.
- Multi-Secret publication is not atomic; backup tooling must validate snapshot completeness and consistency.
- Bootstrap adds startup complexity; regressions can affect normal startup as well as recovery.
- Startup-only restoration requires applying `GardenState` before operator startup, or restarting the operator after applying `GardenState`.
- Snapshot freshness depends on synchronization and external backup frequency, without atomicity with the etcd backup.

## Alternatives

### Restoration Trigger

| Approach | Administrator workflow | Tradeoff |
| --- | --- | --- |
| 1. Create `Garden` before `GardenState` | Create a paused `Garden` using a `wait-for-state` operation, apply `GardenState`, then request `restore`. | Requires several ordered actions and correct annotations; the separately supplied `Garden` may drift from the saved state. |
| 2. Create `Garden` after `GardenState` with explicit restore intent | Install the operator, apply `GardenState`, then create `Garden` with a `restore` operation. | Explicit intent, but still requires a separately supplied `Garden` and correct annotation. |
| 3. Infer restoration on `Garden` creation | Install the operator, apply `GardenState`, then create `Garden`; the reconciler detects existing `GardenState` and restores. | Fewer annotations, but implicit behavior and possible drift between the supplied `Garden` and saved state. |
| 4. Annotate `GardenState` to request restoration | Install the operator, apply `GardenState`, then annotate its Garden Secret to request restoration. | Explicit intent and no startup ordering constraint, but requires an additional controller and action. |
| 5. Restore automatically when `GardenState` appears | Install the operator, then apply `GardenState`; a controller creates and restores the embedded `Garden`. | No startup ordering constraint, but introduces a continuously active restoration trigger and an additional controller. |
| 6. Restore during operator startup | Apply `GardenState`, then start the operator; bootstrap restores the embedded `Garden` when none exists. | Minimal recovery actions and no separate `Garden` manifest, but requires startup ordering and a safe, resumable bootstrap. |

Option 6 is chosen for minimal recovery actions, a `Garden` restored from the same snapshot as its dependencies, and no continuously active restoration controller.
It trades startup ordering and bootstrap coordination for fewer manual steps.
Options 1 through 3 need not embed the `Garden`, but require independently supplied compatible configuration; options 4 and 5 retain the embedded `Garden` and add a controller.

### State Storage and Backup

- **Dedicated CRD:** Offers API/schema validation but must be installed before applying `GardenState`. Secrets support sensitive data, configured encryption at rest, and pre-CRD application.
- **Documentation only:** Less implementation effort, but retains manual restoration ordering and status patching instead of testing these in code.
- **Direct object-store backup:** Couples recovery to storage clients, credentials, and encryption handling. External backup tooling keeps these choices with landscape operators.
- **Generic resource backup:** Can back up `GardenState`, but does not replace restoration-specific ordering, status initialization, extension recovery, and HA etcd bootstrap.
