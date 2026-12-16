# GEP-0080: Introduce `GardenState` resource for `Garden` restoration

## Summary

Disaster recovery for Gardener landscapes currently involves many manual steps, distributed backup contents, and little automation assistance from the platform itself.
This proposal introduces `GardenState`, a state payload stored in a native Kubernetes `Secret`, to automate Garden restoration into a replacement runtime cluster.
It bundles the `Garden`, `persist=true`-labeled `Secret`s, `Garden`-referenced `Secret`s and `ConfigMap`s, operator `Extension` definitions, and extension controller state. The virtual Garden's etcd backup remains separate.

## Motivation

Recovery currently requires manually identifying resources and restoring them in the correct order, including resource `.status` subresources needed to preserve credentials, encryption keys, and backup bucket identity.
`GardenState` replaces this resource inventory with a single `Secret` and moves restoration ordering and HA etcd bootstrap into testable operator code.
External backup tooling and storage remain the landscape operator's choice.

### Goals

- Reduce manual resource and status restoration to applying the `GardenState` `Secret` and starting the `gardener-operator`, once recovery prerequisites are met.
- Bundle runtime restoration inputs in one well-known `Secret`, alongside the separate virtual Garden etcd backup.
- Provide an automated end-to-end test that validates the `GardenState` restoration path on every relevant change, creating ongoing confidence in the procedure.

### Non-Goals

- Automating backup scheduling or off-cluster storage of `GardenState`. This remains the responsibility of the landscape operator.
- Replacing the virtual Garden etcd backup or embedding its contents in `GardenState`.
- Provisioning the replacement runtime cluster or fencing actors in the previous runtime cluster.
- Capturing provider-internal state that is not exposed through the supported extension resources' `.status.state` or `.status.resources`, or through persisted `Secret`s and `ConfigMap`s.
- Restoring or cloning a live productive landscape backup into a parallel isolated cluster with rewritten domains or backup buckets while the original landscape remains active, as well as defining landscape-specific disaster-recovery drill procedures.

## Proposal

The `gardener-operator` maintains `GardenState` through a dedicated state controller, independently of Garden reconciliation.
It collects after successful `Garden` reconciliation, on operator `Extension` changes, and periodically.
At startup, a bootstrapper restores its contents when no `Garden` exists, then hands off to the regular reconciler with operation type `Restore`.
An interrupted bootstrap must be resumed before reconciliation is allowed.

### Notes/Constraints/Caveats

- The landscape operator must apply the `GardenState` `Secret` before `gardener-operator` startup; applying it later requires a restart. Its namespace must exist, and operator installation must supply the `Garden` and operator `Extension` CRDs before bootstrap.
- Recovery requires a usable etcd backup and valid backup-storage and DNS credentials. Although `Garden`-referenced `Secret`s and `ConfigMap`s are persisted in `GardenState`, operators can pre-apply updated credentials or overrides before startup. For `ServiceAccountExternalIdentity`s, configure provider trust for the replacement runtime cluster's issuer (see [gardener/gardener#16544](https://github.com/gardener/gardener/pull/16544)).
- The landscape operator must disable or fence actors in the previous runtime cluster to prevent competing updates and preserve a copy of the etcd backup before recovery.
- The landscape operator must use the same Gardener version as the source landscape and adjust runtime-specific settings, such as changed network CIDRs, in the saved `Garden` spec in `garden.yaml` where necessary.

### Risks and Mitigations

- Collection is not atomic across resources or with etcd. The recovery point depends on synchronization and external backup frequency; saved encryption keys and rotation status must match the etcd backup. Take a fresh backup before planned maintenance.
- Missing secret labels or unexposed provider state can leave recovery inputs incomplete. Gardener and extension maintainers must validate collection and restoration through automated tests; landscape operators should run periodic disaster-recovery drills on dedicated non-productive or staging landscapes with equivalent configuration.
- Successful `Garden` deletion also deletes its `GardenState` `Secret`. Recovery from accidental deletion requires an external backup.
- The payload contains credentials and encryption keys. Restrict access through RBAC, configure Secret encryption at rest, and protect external backups independently.

## Design Details

### Storage and State Contents

`GardenState` is stored as a single Kubernetes `Secret` named `garden-state` in the runtime cluster's `garden` namespace, with one data key per payload kind:

| Data key | Payload |
| --- | --- |
| `garden.yaml` | `operatorv1alpha1.Garden`, uncompressed |
| `secrets.yaml.br` | `corev1.SecretList`, Brotli-compressed |
| `configmaps.yaml.br` | `corev1.ConfigMapList`, Brotli-compressed |
| `extensions.yaml.br` | `operatorv1alpha1.ExtensionList`, Brotli-compressed |
| `extension-states.yaml.br` | Extension state and referenced resources, Brotli-compressed |

All payloads use YAML. Because all keys reside in one `Secret`, updates are atomic and require no cross-Secret snapshot IDs or consistency checks.
The `Secret` carries a format version annotation for future schema evolution.
The landscape operator can edit the saved `Garden` spec by decoding and replacing `garden.yaml`, without decompressing other keys.

Local testing and estimation for a representative landscape indicate the following payload sizes:

| Representation | Approximate size |
| --- | --: |
| Combined uncompressed | ~300 KiB |
| Combined with gzip | ~100 KiB |
| Combined with Brotli | ~80 KiB |

This leaves substantial headroom below Kubernetes' 1 MiB `Secret` limit, even with additional `Extension` registrations and referenced `Secret`s and `ConfigMap`s.
Collection and size validation finish before writing; oversized payloads leave the previous `Secret` unchanged and report the offending size.

Collection includes:

- **`Garden`:** The existing API type, including spec and status (including the persisted backup bucket identity); omit conditions.
- **Secrets:** `persist=true`-labeled `Secret`s and `Garden`-referenced `Secret`s in the `garden` namespace (backup, DNS, API server authentication/authorization/audit/admission/SNI, Dashboard/DiscoveryServer, and `.spec.resources`), retaining names, labels, annotations, data, type, and immutability.
- **ConfigMaps:** `Garden`-referenced `ConfigMap`s in the `garden` namespace (such as audit policies, structured authentication/authorization configurations, Dashboard configs/assets, and `.spec.resources`), retaining names, labels, annotations, data, binaryData, and immutability.
- **Operator `Extension`s:** Non-deleting definitions using the existing API type, retaining names, labels, annotations, and spec. Omit status and lifecycle metadata.
- **Extension controller state:** `.status.state`, `.status.resources`, and referenced resource contents for non-deleting `extensions.gardener.cloud` `BackupEntry`, `DNSRecord`, and `Extension` resources in the `garden` namespace. Entries without state or references are omitted; collection is independent of `persist=true`.

Prune resource versions, UIDs, managed fields, timestamps, finalizers, and owner references from saved objects. Retain names, labels, and annotations.

Only the extension-state payload needs a new wrapper; it is not a served API resource:

```golang
type ExtensionStateData struct {
	ExtensionStates     []gardencorev1beta1.ExtensionResourceState `json:"extensionStates,omitempty"`
	ReferencedResources []gardencorev1beta1.ResourceData           `json:"referencedResources,omitempty"`
}
```

### Backup Bucket Identity

When `.spec.virtualCluster.etcd.main.backup.bucketName` is unset, `gardener-operator` currently derives the backup bucket name from `garden-<UID>`.
Mutating `.spec.virtualCluster.etcd.main.backup.bucketName` during restoration is unsafe because the field is immutable and GitOps tools (such as Flux) re-applying the original `Garden` manifest without `bucketName` would fail validation or conflict.

Instead, `gardener-operator` persists the effective main etcd backup bucket name in `Garden.status` during normal reconciliation.
Bucket resolution checks `.spec.virtualCluster.etcd.main.backup.bucketName` first, then the saved value in `Garden.status`, and finally falls back to `garden-<UID>` for existing `Garden`s whose status has not yet been updated.
Because `Garden.status` is preserved in `GardenState` and patched during bootstrap, the original backup bucket identity survives restoration without modifying `Garden.spec`.

### State Synchronization

A `garden-state` controller watches successful `Garden` reconciliations and operator `Extension` creation, deletion, and spec changes, including deployment configuration.
It also performs periodic synchronization to capture secret, configmap, and extension-state changes without forcing `Garden` reconciliation.
Collection is serialized and skipped while the `Garden` is deleting, reconciling, or restoring; skipped work is retried. State writes and deletion cleanup must be coordinated so no in-flight write recreates a deleted `garden-state` `Secret`.
`OperatorConfiguration.controllers.gardenState` configures `syncPeriod`.
Synchronization failures are reported via Kubernetes `Warning` Events on the `Garden` resource, structured error logs, and controller-runtime reconcile error metrics, and are retried with exponential backoff independently of `Garden` reconciliation (avoiding status write contention with the `garden` and `garden-care` controllers).

### Feature Gate and Graduation

A `GardenState` feature gate in `gardener-operator` guards both `garden-state` controller synchronization and startup bootstrap restoration.
Disabling the feature gate stops synchronization and startup bootstrap without deleting an existing `garden-state` `Secret`.

- **Alpha** (default `false`): Initial implementation behind the feature gate, exercised in local setups and CI.
- **Beta** (default `true`): Unit, integration, and automated end-to-end restoration tests (including HA etcd scale-up and credential-rotation states) pass reliably, and the state format is stable across upgrades.
- **GA** (locked `true`): Proven in non-productive landscape disaster-recovery drills and across Gardener releases without regressions; the feature gate can subsequently be removed.

### Garden Deletion

The operator retains the last `garden-state` `Secret` while deleting Garden components and does not synchronize new state for a deleting `Garden`.
After component cleanup succeeds, it deletes `garden-state` and confirms its absence before removing the existing `Garden` finalizer. Failed Secret deletion is retried and blocks finalizer removal.
This prevents a completed deletion from triggering restoration on operator restart. External backups remain the safeguard against accidental deletion.
Owner references are avoided: saved references to the old Garden UID could garbage-collect recovery inputs in a replacement cluster, and asynchronous cleanup could race startup restoration.

### Startup Bootstrap and Reconciliation Handoff

Applying the `garden-state` `Secret` and starting the operator (with the `GardenState` feature gate enabled) constitute the administrator's recovery request; no additional annotation is required.
Without `garden-state`, startup continues normally. An existing `Garden` prevents a new bootstrap, but an interrupted bootstrap belonging to it must be resumed.
The bootstrapper reads `garden-state` by its well-known name and validates its format version and payloads.

Run bootstrap through the existing `controllerutils.ControlledRunner`, after leader election and before registering controllers.
This serializes bootstrap across operator replicas and prevents reconciliation until restoration inputs and Garden status are ready.
Webhook serving must remain available; bootstrap does not add a pod readiness gate.

The bootstrapper performs the following steps before allowing Garden reconciliation:

1. Validate the complete `garden-state` payload before restoring any resources.
2. Restore `persist=true` `Secret`s, `Garden`-referenced `Secret`s and `ConfigMap`s, and operator `Extension` definitions; these definitions allow runtime extension controllers to be reinstalled. Referenced `Secret`s and `ConfigMap`s are created only if absent, allowing operators to pre-apply updated credentials or overrides before startup.
3. Create the `Garden` from saved metadata and spec, without mutating `.spec.virtualCluster.etcd.main.backup.bucketName`. Add `operator.gardener.cloud/restore-bootstrapping=true` to identify an interrupted bootstrap.
4. Patch saved status through the status subresource (preserving credential rotation state and effective backup bucket identity), clearing conditions and setting `.status.lastOperation` to type `Restore` and state `Pending`.
5. Remove the bootstrap annotation, then allow controller registration.

Creation and status patching require separate API requests. On restart or leader failover, resume bootstrap only for a `Garden` carrying `operator.gardener.cloud/restore-bootstrapping=true`; otherwise, leave an existing `Garden` untouched.
Retries accept identical restored `persist=true` secrets and `Extension` definitions (and existing pre-applied referenced `Secret`s and `ConfigMap`s), failing on conflicting contents for operator-managed resources. Interrupted status restoration is repeated before removing the annotation.
External deployment tooling must not create a competing `Garden` during recovery; pod readiness is not a restoration-completion signal.

### Restore-Aware Garden Reconciliation

The reconciler retains `Restore` across failed attempts until success. Normal deployment is reused with these changes:

1. Read `GardenState` and restore main etcd `BackupEntry` state and referenced resources, using the preserved backup bucket identity from `Garden.status` (or `.spec` if explicitly set).
2. Follow HA Shoot restoration: deploy main and events etcd with one replica while main etcd requires restoration; main etcd restores data from its separate backup. On retries, do not scale down an already restored main etcd at the configured replica count.
3. Use component restoration operations for DNS records and extensions at their lifecycle points before and after kube-apiserver deployment.
4. Wait for etcd and bring up kube-apiserver with restored credentials and encryption configuration.
5. Once kube-apiserver is ready, scale both etcds to the configured replica count and wait for readiness, matching the HA Shoot flow.
6. Bring up gardener-apiserver and remaining components, complete reconciliation, and trigger a fresh state synchronization.

Single-replica bootstrap avoids independently restoring several HA members but temporarily reduces redundancy. Additional members join and synchronize during scale-up.

### Validation

Tests must cover per-key payload round-trips and size limits, edits to the saved `Garden` spec, referenced `Secret` and `ConfigMap` restoration (including pre-applied overrides), `Garden.status` backup bucket identity preservation without spec mutation, feature gate enablement and disablement, normal startup, complete resource and status restoration, and interruption/leader failover during bootstrap.
Controller tests must cover `Extension` deployment changes, periodic collection, and write failures (verifying `Warning` Events, error logging/metrics, and retries without blocking `Garden` reconciliation).
Deletion tests must verify state retention during failed component cleanup, retries on `Secret` deletion failure, and no restoration after completed `Garden` deletion.
An end-to-end test must restore into a replacement runtime cluster from an etcd backup, verify pre-disaster data and credentials, and exercise HA scale-up and credential-rotation states.
Gardener and extension maintainers are responsible for automated collection and restoration tests, including provider-specific validation before claiming coverage. Landscape operators are not required to restore after every update; periodic drills on dedicated non-productive or staging landscapes validate their landscape configuration and external prerequisites (such as workload-identity provider trust). Landscape-specific drill procedures and parallel cloning of live productive landscapes are out of scope for this proposal.

## Drawbacks

- The single `Secret` remains bounded by Kubernetes' 1 MiB limit, even with Brotli compression. Oversized payloads (for example, from large referenced `ConfigMap`s) require reducing payloads or disabling the `GardenState` feature gate and using an alternative backup procedure.
- Bootstrap adds startup complexity; regressions can affect normal startup as well as recovery.
- Startup-only restoration requires applying `GardenState` before operator startup, or restarting the operator after applying `GardenState`.
- State freshness depends on synchronization and external backup frequency, without atomicity with the etcd backup.

## Alternatives

### Restoration Trigger

| Approach | Administrator workflow | Tradeoff |
| --- | --- | --- |
| 1. Create `Garden` before `GardenState` | Create a paused `Garden` using a `wait-for-state` operation, apply `GardenState`, then request `restore`. | Requires several ordered actions and correct annotations; the separately supplied `Garden` may drift from the saved state. |
| 2. Create `Garden` after `GardenState` with explicit restore intent | Install the operator, apply `GardenState`, then create `Garden` with a `restore` operation. | Explicit intent, but still requires a separately supplied `Garden` and correct annotation. |
| 3. Infer restoration on `Garden` creation | Install the operator, apply `GardenState`, then create `Garden`; the reconciler detects existing `GardenState` and restores. | Fewer annotations, but implicit behavior and possible drift between the supplied `Garden` and saved state. |
| 4. Annotate `GardenState` to request restoration | Install the operator, apply `GardenState`, then annotate `garden-state` to request restoration. | Explicit intent and no startup ordering constraint, but requires an additional controller and action. |
| 5. Restore automatically when `GardenState` appears | Install the operator, then apply `GardenState`; a controller creates and restores the embedded `Garden`. | No startup ordering constraint, but introduces a continuously active restoration trigger and an additional controller. |
| 6. Restore during operator startup | Apply `GardenState`, then start the operator; bootstrap restores the embedded `Garden` when none exists. | Minimal recovery actions and no separate `Garden` manifest, but requires startup ordering and a safe, resumable bootstrap. |

Option 6 is chosen for minimal recovery actions, a `Garden` restored from the same state payload as its dependencies, and no continuously active restoration controller.
It trades startup ordering and bootstrap coordination for fewer manual steps.
Options 1 through 3 need not embed the `Garden`, but require independently supplied compatible configuration; options 4 and 5 retain the embedded `Garden` and add a controller.

### State Storage and Backup

- **Multiple `Secret`s (one per data kind):** Increases size headroom per kind, but introduces non-atomic updates and cross-Secret snapshot-ID validation complexity. Given the ~80 KiB compressed footprint, a single `Secret` with multiple data keys is simpler and atomic.
- **Dedicated CRD:** Offers API/schema validation but must be installed before applying `GardenState`. Secrets support sensitive data, configured encryption at rest, and pre-CRD application.
- **Documentation only:** Less implementation effort, but retains manual restoration ordering and status patching instead of testing these in code.
- **Direct object-store backup:** Couples recovery to storage clients, credentials, and encryption handling. External backup tooling keeps these choices with landscape operators.
- **Generic resource backup:** Can back up `GardenState`, but does not replace restoration-specific ordering, status initialization, extension recovery, and HA etcd bootstrap.
