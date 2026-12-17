# GEP-0083: Unify `gardenlet` Lifecycle

## Summary

This GEP proposes to extend the existing `Gardenlet` resource (`seedmanagement.gardener.cloud`) with a `shootRef` field so it can also be used to bootstrap managed seeds, making it the single API for deploying and upgrading all `gardenlet`s.
The `ManagedSeed{Set}` APIs are deprecated and eventually removed.

In the same effort, `gardenlet`s stop registering their own `Seed` resource at startup.
The `Seed` becomes a regular garden API resource authored directly by the landscape operator, and the `gardenlet`'s authorization is narrowed so it may no longer write `Seed.spec`.

The two changes are complementary: the first unifies the lifecycle model; the second removes a class of privilege escalation in which a compromised `gardenlet` rewrites its own `Seed` spec.

## Motivation

### Two divergent lifecycle models

Today there are two separate paths to run a `gardenlet`:

- **Unmanaged seeds** where `gardenlet` is deployed directly via its Helm chart (by a person or by some automation/operator/controller) have a `Gardenlet` resource *only when self-upgrade is enabled* — it is opt-in today: the [chart's `selfUpgrade`](https://github.com/gardener/gardener/blob/8d067240f5284279481cf5e78977f83e1f1fded8/charts/gardener/gardenlet/values.yaml#L236-L242) values render a `gardenlet-selfupgrade-config` `ConfigMap`, which the `gardenlet` turns into a `Gardenlet` resource at startup ([`createSelfUpgradeConfig`](https://github.com/gardener/gardener/blob/8d067240f5284279481cf5e78977f83e1f1fded8/cmd/gardenlet/app/app.go#L671-L697)); without it, no `Gardenlet` resource exists.
- **Managed seeds** use the `ManagedSeed` API, reconciled by the *parent* `gardenlet` through the shared `gardenletdeployer` actuator, which deploys the child `gardenlet`'s Helm chart into the shoot cluster. The parent keeps reconciling it for the resource's lifetime — no self-upgrades.

The result is two code paths and two sets of API machinery for the same component.
Notably, a `Gardenlet` resource for a managed seed is explicitly *rejected* by admission today — the two worlds are kept apart by design.

> [!NOTE]
> **Self-hosted shoots** always have a `Gardenlet` resource with self-upgrade enabled ([GEP-28](../0028-self-hosted-shoot-clusters/README.md)).

### `Seed` self-registration as a privilege escalation vector

At startup, the `gardenlet` creates or patches its own `Seed` from the `seedConfig` in its `GardenletConfiguration`:

```go
// cmd/gardenlet/app/app.go — registerSeed()
controllerutils.GetAndCreateOrMergePatch(ctx, gardenClient, seed, func() error {
    // ...
    seed.Spec = g.config.SeedConfig.Spec // entire Seed spec written verbatim
    // ...
})
```

This happens on first startup and on every restart.
A compromised `gardenlet` can therefore set an arbitrary `Seed.spec` — e.g. point reference fields at credentials it should not read, or alter scheduling-relevant configuration.

[PR #15802](https://github.com/gardener/gardener/pull/15802) added the `AllowlistSeedReferences` feature gate. It is a *referenced-resource* allowlist: the `gardener-apiserver` requires every resource referenced from a `Seed` spec (`.spec.backup.credentialsRef`, the `.spec.dns.*.credentialsRef` fields, `.spec.resources[].resourceRef`) to carry a `seed.gardener.cloud/names` annotation naming the seed.
This narrows *reference abuse* but does not remove the `gardenlet`'s write access to its own `Seed.spec`, and the allowlist itself needs ongoing maintenance.
The structural fix is to take `Seed.spec` authorship away from the `gardenlet` entirely.

### `Seed` cannot be edited directly

Self-registration is also unintuitive for operators: editing a `Seed` directly does not stick, because the `gardenlet` reverts it to its `seedConfig` on the next restart.
Every change has to go through the `gardenlet`'s component config instead — embedded in the `ManagedSeed`, the `Gardenlet` resource, or the Helm values.
For example, relocating etcd backups ([gardener#16127](https://github.com/gardener/gardener/pull/16127)) requires the `confirmation.gardener.cloud/change-backup` annotation on the `Seed`; it must be set via `seedConfig`, as the `gardenlet` removes it from the `Seed` otherwise.
The same PR notes that this `ManagedSeed` → `Seed` indirection makes validating such changes difficult.

### Goals

- Make self-upgrade (and thus the `Gardenlet` resource) mandatory for unmanaged seeds too — it already is for self-hosted shoots — rather than the opt-in it is today. This makes the `Gardenlet` resource the single source of truth for a `gardenlet`'s deployment: the self-upgrade controller continuously reconciles the running deployment to match it, so lifecycle management flows through the resource rather than through ad-hoc, out-of-band `helm` operations.
- Bootstrap managed seeds via the `Gardenlet` resource with a new `shootRef` field.
- Deprecate and eventually remove the `ManagedSeed` API (and the `ManagedSeedSet` API as well — already planned for removal, see [hackathon#52](https://github.com/gardener/hackathon/issues/52)).
- Remove the `gardenlet`'s ability to author its own `Seed` desired state; forbid it from creating `Seed`s or changing `Seed.spec`, while keeping its status and its own metadata writable.
- Drop `seedConfig` from `GardenletConfiguration` — the landscape operator manages the `Seed` resource directly.
- Unify the "initial deployment by a parent, self-upgrade thereafter" model across all seed kinds, including jittered self-upgrades.

### Non-Goals

- Changing how the `gardenlet` reports `Seed.status` (health, capacity, conditions) — that stays in the `gardenlet`.
- Changing the TLS bootstrapping mechanism.
- Coordinating `Gardenlet` and `Seed` updates — `Gardenlet` and `Seed` stay separate, independently updated resources (see [Update order](#update-order)).

## Proposal

### 1. Extend the `Gardenlet` resource with `shootRef`

A new optional field references the `Shoot` to be registered as a seed:

```yaml
apiVersion: seedmanagement.gardener.cloud/v1alpha1
kind: Gardenlet
metadata:
  name: my-seed      # equals the Seed name (existing convention)
  namespace: garden
spec:
  shootRef:              # new, Shoot the gardenlet runs in; set for managed seeds AND self-hosted shoots
    name: my-shoot
  deployment: { ... }
  config:
    apiVersion: gardenlet.config.gardener.cloud/v1alpha1
    kind: GardenletConfiguration
    # no seedConfig anymore (see §3)
```

`shootRef` is the explicit link from a `Gardenlet` to the `Shoot` it runs in.
It is a `LocalObjectReference`, so the referenced `Shoot` always lives in the `garden` namespace alongside the `Gardenlet` — as today, this GEP does not change it.
The three kinds are distinguished as follows:

- **Unmanaged seed** → `shootRef` absent. Unchanged.
- **Managed seed** → `shootRef` set; the resource is named after its `Seed`. The *parent* `gardenlet` (responsible for the shoot's seed) performs the **initial** deployment of the child `gardenlet` into the shoot cluster via the existing `gardenletdeployer` actuator, then stops — mirroring what `gardener-operator` already does for unmanaged seeds. Subsequent upgrades are self-upgrades. (Today: the separate `ManagedSeed` API.)
- **Self-hosted shoot** → `shootRef` set; the resource is named `self-hosted-shoot-<shoot-name>` and no `Seed` belongs to it. The prefix is what distinguishes a *shoot* `gardenlet` from a *seed* `gardenlet` (as today); validation enforces that it matches `shootRef`.

`shootRef` is immutable, and a `Shoot` is referenced by at most one seed `Gardenlet` (as `ManagedSeed` admission ensures today).

The admission restriction that currently rejects `Gardenlet` resources for managed seeds is lifted for the `shootRef` case.

The `bootstrap` and `mergeWithParent` fields of `ManagedSeed.spec.gardenlet` are **not** carried over.
`bootstrap` is obsolete now that a virtual garden always exists and bootstrap tokens can be used uniformly (`gardener-operator` is THE deployment model for Gardener).
`mergeWithParent` is dropped together with any implicit merging: `Gardenlet.spec.config` and `.spec.deployment` are the complete desired state, because the self-upgrade controller reconciles purely from them — values inherited from the parent only at initial deployment would be reverted by the first self-upgrade.
This matches how `gardener-operator` already deploys unmanaged seeds.

> [!NOTE]
> **Promoting a self-hosted shoot to a seed.**
> The cluster's own shoot `gardenlet` keeps its `Gardenlet` resource (`self-hosted-shoot-<shoot-name>`) unchanged.
> Promotion adds a *second* `Gardenlet` resource — the seed `gardenlet`, named after its `Seed` — referencing the same `Shoot`, plus the `Seed` itself.
> The shoot `gardenlet` performs the initial deployment of the seed `gardenlet`; afterwards the seed `gardenlet` self-upgrades. (Today this is done via a `ManagedSeed`.)

### 2. Mandatory self-upgrade, unified with jitter

Self-upgrade becomes mandatory for unmanaged seeds as well — self-hosted shoots already have it — so that every `gardenlet` always has a `Gardenlet` resource.
The opt-in `selfUpgrade` chart values and the `gardenlet-selfupgrade-config` `ConfigMap` indirection are removed; the resource is created unconditionally.

All `gardenlet`s converge on: *parent deploys once, `gardenlet` self-upgrades thereafter.*
For unmanaged seeds the "parent" is `gardener-operator`; for managed seeds it is the `gardenlet` hosting the shoot's control plane; for self-hosted shoots it is the `gardenadm connect` call ([ref](https://github.com/gardener/enhancements/pull/86#discussion_r4869394407)); for a promoted self-hosted shoot it is the shoot `gardenlet`.
For seed `gardenlet`s, the parent deploys until the child has taken over, i.e. until a `gardenlet` has reported `.status.gardener` in the `Seed`.
Today, `gardener-operator` stops once the `Seed` exists, which no longer works since the operator may create the `Seed` first.
To recover a `gardenlet` that broke its own self-upgrade, all parents honor `gardener.cloud/operation=force-redeploy`, as `gardener-operator` does today.

One special case persists for unmanaged seeds, as today: if the seed cluster is not network-reachable from `gardener-operator`, the `gardenlet` Helm chart is deployed into the seed manually, once (by a person or by some external automation).
From then on, the self-upgrade mechanism takes over.

> [!IMPORTANT]
> Besides deploying the `gardenlet` Helm chart into the seed cluster, this manual deployment must also create the `Gardenlet` (and `Seed`) resource in the garden cluster.
> The `gardenlet` will no longer be able to self-create it via today's `gardenlet-selfupgrade-config` `ConfigMap` indirection.

Today, only the `ManagedSeed` controller staggers rollouts: the parent `gardenlet` delays periodic `ManagedSeed` reconciliations (and, with `jitterUpdates`, spec updates) by a random offset within a configurable window (default `SyncJitterPeriod` `5m`).
In the new model each `gardenlet` jitters its *own* self-upgrade, so upgrades still spread over the window instead of hitting `gardener-apiserver` all at once — see [Jitter](#jitter).

### 3. `Seed` authored by the landscape operator

The `gardenlet` no longer creates or writes its `Seed` at startup; it waits until its `Seed` exists.
The `Seed` is created and updated by the landscape operator (a person, or deployment tooling such as Flux), like any other garden API resource.
For managed seeds, admission defaults and validates the `Seed` from the `Shoot` referenced by its `Gardenlet` (as `ManagedSeed` admission does today), so the `Gardenlet` is created first.

- The `gardenlet` loses the ability to **create** `Seed`s and to modify `Seed.spec`; it may still update `status` and the metadata it owns (its finalizers and operational annotations). This is enforced structurally via a new `metadata` subresource — see [Restricting `gardenlet` to metadata and status](#restricting-gardenlet-to-metadata-and-status) — not by diffing spec on admission.
- No `gardenlet` (including parent `gardenlet`s) may write `Gardenlet.spec` — otherwise it could change its own deployment or config. It only writes `Gardenlet.status` and, via a `gardenlets/metadata` subresource, operation annotations (e.g. removing `renew-kubeconfig`, or `force-redeploy` as a parent).
- `seedConfig` is removed from `GardenletConfiguration`. Where the `gardenlet` reads `SeedConfig.Spec` today, it reads the live `Seed` object it already watches. Its seed identity (today `SeedConfig.Name`, used ~24×) moves to a plain `seedName` field, which must equal the `Gardenlet` name (§1).
  The `gardenlet` needs it before it can talk to the garden (TLS bootstrapping requests a client certificate for `gardener.cloud:system:seed:<name>`), so it cannot be looked up there.
  It is set from the `Gardenlet` name when the chart is rendered; a manual Helm deployment sets it in the values.
  Shoot `gardenlet`s of self-hosted shoots need no such field: as today, they read their `Shoot` from the `shoot-info` `ConfigMap` in `kube-system` and derive their `Gardenlet` name (`self-hosted-shoot-<shoot-name>`).
- With self-registration gone, the `AllowlistSeedReferences` mitigation becomes unnecessary and can be retired.

`Gardenlet` and `Seed` are updated independently; there is no coordination between them.
Ordering dependent changes is the operator's responsibility — see [Update order](#update-order).

### 4. Deletion

Today, teardown is orchestrated differently per kind: for managed seeds the parent `gardenlet` deletes the `Seed`, waits for the child `gardenlet` to clean it up, then removes the child `gardenlet` and the `garden` namespace from the shoot; for unmanaged seeds it is a manual operator task (delete `Seed`, then the `gardenlet` deployment).
Since the parent steps back after the initial deployment (§2), deletion is unified into a single **self-deletion** flow.

Deleting the `Seed` is the trigger (as today).
The in-cluster `gardenlet` drains and cleans up the `Seed` exactly as it does today, and then — this is the new part — removes **its own** resources (e.g. its Helm release) from its hosting cluster.
This happens after it removed the `Seed` finalizer and only needs access to the hosting cluster, as it may lose its garden access once the `Seed` is gone.
It deletes the `garden` namespace only if its deployer created it (marked with a label), e.g. for managed seeds — on a garden runtime cluster, `garden` also hosts `gardener-operator` and the virtual garden control plane.
This is the tail of today's `gardenletdeployer.Actuator.Delete` (`deleteGardenlet` + `deleteGardenNamespace`), relocated from the parent to the `gardenlet` itself.

The `Gardenlet` resource needs no finalizer: it carries a controlling owner reference to its `Seed` (or `Shoot`, for self-hosted shoots) ([gardener#16441](https://github.com/gardener/gardener/pull/16441)).
With the default background propagation, garbage collection only removes it once the owner is *gone*, so it remains editable while the `Seed` deletion is in progress — e.g. to fix a `gardenlet` misconfiguration that blocks it.

Since the `gardenlet` reaps itself from *inside* its hosting cluster, the non-network-reachable unmanaged seed (§2) needs no special teardown path.

Before its `Seed` exists, a `gardenlet` cannot be triggered to delete itself.
In this case, the operator deletes the `Gardenlet` and uninstalls the `gardenlet` from its hosting cluster manually (for managed seeds, deleting the `Shoot` removes it as well).

> [!IMPORTANT]
> Self-deletion is the classic "who turns out the last light" problem: the `gardenlet` is deleting the very deployment it runs in.
> The deletion must be issued such that it completes without a surviving watcher to confirm it — e.g. its `Deployment` first, the `gardenlet`'s cluster-scoped RBAC last, within the pod's termination grace period. The exact ordering is settled during implementation.

## Design Details

### API change

```go
// GardenletSpec (pkg/apis/seedmanagement/types_gardenlet.go)
type GardenletSpec struct {
    Deployment          GardenletSelfDeployment
    Config              runtime.Object
    KubeconfigSecretRef *corev1.LocalObjectReference

    // ShootRef references the Shoot the gardenlet runs in. It is set for managed
    // seeds and for self-hosted shoots.
    // +optional
    ShootRef *corev1.LocalObjectReference
}
```

`SeedConfig` is replaced by `SeedName string` in `GardenletConfiguration` (see §3).
The `bootstrap` and `mergeWithParent` fields of `ManagedSeed.spec.gardenlet` are not ported (see §1).

### Restricting `gardenlet` to metadata and status

The `gardenlet` must be prevented from writing `Seed.spec`.
The first attempt at a general spec-immutability guard — [PR #15764](https://github.com/gardener/gardener/pull/15764), which rejected `.spec` modifications on UPDATE in the `seed-restriction` and `shoot-restriction` admission handlers — had to be reverted for `Shoot`s ([PR #15974](https://github.com/gardener/gardener/pull/15974)): mutating webhooks and API defaulting change `.spec` fields *before* the object reaches the handler, so the deep-equal comparison produced false positives and broke reconciliations ([issue #15992](https://github.com/gardener/gardener/issues/15992)).

Instead, we make the restriction **structural** by introducing a new `metadata` subresource (e.g. `seeds/metadata`, `shoots/metadata`, `gardenlets/metadata`), analogous to the existing `status` subresource.
Carving write access to parts of an object into subresources is a well-established Kubernetes pattern — besides `status`, core Kubernetes exposes `scale` (on `Deployment`/`StatefulSet`), `finalize` (on `Namespace`), and `approval` (on `CertificateSigningRequest`).
The `metadata` subresource can only write `metav1.ObjectMeta` (labels, annotations, finalizers, `ownerReferences`, …), never `.spec`.
The `gardenlet` performs all its metadata mutations through it, and the `Seed`/`Shoot`/`Gardenlet` authorizers grant it only the `status` and `metadata` subresources — never `create`/`update`/`patch` on the resource itself.
With no permission to write the main resource, the `gardenlet` *cannot* change `.spec` at all — there is nothing to diff and no false positives.

`Seed` labels are scheduling-relevant as well (e.g. `seedSelector`s, `ControllerRegistration` policies), so the `seed-restriction` admission plugin further limits `metadata` writes to the keys the `gardenlet` owns: known finalizers and operational annotations such as `gardener.cloud/operation`.
The `seed.gardener.cloud/self-hosted-shoot-cluster` label, set by `registerSeed` today, is set by the seed admission plugin instead, when a self-hosted `Shoot` of the same name exists in `garden`.

This also re-establishes spec-immutability for `gardenlet`-initiated `Shoot` updates ([issue #15992](https://github.com/gardener/gardener/issues/15992)).

### Update order

Today, the `gardenlet` writes its own `Seed.spec` before it reconciles, so a new version always runs against the spec shipped with it.
This coupling goes away: without coordination, a `gardenlet` may reconcile a `Seed.spec` written for an older or newer version.

- **New `gardenlet`, old `Seed.spec`** is safe: new `Seed` API fields are optional, and the `gardenlet` must handle them being unset.
- **Old `gardenlet`, new `Seed.spec`** is the operator's responsibility. Before applying `Seed.spec` changes that depend on a new version or config, the operator must wait for the `Gardenlet` rollout to complete (see below). Independent changes may be applied together.

This is the usual practice elsewhere in Gardener, e.g. rolling out a `Garden` before using new `Project` fields, and is documented accordingly.
Tooling such as Flux can express it via dependencies between resources.

Similarly, parent and child `gardenlet`s are upgraded independently.
Today, a managed seed's `gardenlet` follows its parent, as it is deployed from the parent's chart and image by default.
Now, a child may be upgraded before its parent.
We do not expect issues from this: `gardenlet`s only interact via the garden API, whose compatibility is covered by the [version skew policy](https://github.com/gardener/gardener/blob/master/docs/deployment/version_skew_policy.md) relative to `gardener-apiserver`.

`Gardenlet.status` follows the [`kstatus`](https://github.com/kubernetes-sigs/cli-utils/blob/master/pkg/kstatus/README.md) conventions, replacing today's `GardenletReconciled` condition.
Each state is readable from the condition status alone, so tooling such as Flux can wait for a rollout without custom health checks.
The self-upgrade controller maintains it:

| State | `Reconciling` | `Stalled` | `Ready` |
| --- | --- | --- | --- |
| Rollout of generation `N` in progress (chart applied) | `True` | `False` | `False` |
| Rollout complete (no pods of an older `ReplicaSet` left, `gardenlet` `Deployment` available) | `False` | `False` | `True` |
| Rollout failed (persistent chart apply error, or the `gardenlet` `Deployment` exceeded its progress deadline) | `False` | `True` | `False` |

When the rollout of `N` starts, `observedGeneration` is set to `N` in the same status update as the conditions, so a stale `Ready=True` never pairs with a new generation.
A rollout is complete when `observedGeneration` equals `metadata.generation` and `Ready` is `True`.
Transient errors are retried and keep `Reconciling=True`.

If the pod template changes, the old pod starts the rollout and is replaced; the new pod re-applies the chart (a no-op) and reports completion.
A stuck rollout (e.g. a crash-looping new pod) never completes.

> [!NOTE]
> **Accepted edge case.** If an operator applies a dependent `Seed.spec` change too early, an old `gardenlet` reconciles it.
> Usually it just ignores the unknown field, but it may misbehave — e.g. a feature is fixed in a hotfix release, and the operator enables it in the `Seed` while rolling out the hotfix, so the old, buggy version acts on it.
> Operators are recommended to wait for the `Gardenlet` rollout to complete (`Ready=True`) before applying a new `Seed.spec`.

### Jitter

Each `gardenlet` jitters its own self-upgrade: when `Gardenlet.spec` changes (`observedGeneration` < `metadata.generation`), it waits a random delay within a configurable window before applying its chart, so a version bump across the fleet spreads over the window.
Periodic re-applies of an unchanged spec are not jittered: they do not roll anything out. (Today, they are jittered only because changes to the parent's config reach child `gardenlet`s via `mergeWithParent` on resync, which is dropped, see §1.)
Newly created `Gardenlet`s reconcile immediately, and the `gardener.cloud/operation=reconcile` annotation skips the jitter for an urgent rollout.
Since operators wait for the rollout to complete before updating dependent `Seed.spec` fields (see [Update order](#update-order)), jitter only delays such changes, it does not break them.

### Migration

Nothing is auto-created or auto-converted: hands-off conversion across the many deployment setups is where the traps hide.
Instead, migration is a conscious, per-seed operator task.

**Phase 1 — deprecate and introduce.**
Deprecate the `ManagedSeed{Set}` API and `seedConfig` in `GardenletConfiguration`.
Allow `Gardenlet` resources with `shootRef`, introduce `seedName`, and make `seedConfig` optional: a `gardenlet` with `seedName` instead of `seedConfig` does not register its `Seed` but waits for the existing one.

**Phase 2 — migrate (per seed, human-driven).**
For a **managed seed**: delete the `ManagedSeed` *without* triggering teardown — an orphaning annotation makes the parent `gardenlet`'s controller skip the delete flow, leaving the child `gardenlet`, its `Seed`, and the `garden` namespace running untouched.
Then create a `Gardenlet` with `shootRef` and without `seedConfig` to adopt the running `gardenlet`; self-upgrade takes over.
The parent does not deploy again, since the `Seed` already has `.status.gardener`.
If the `ManagedSeed` relied on `mergeWithParent`, the `Gardenlet`'s `.spec.config` and `.spec.deployment` must carry the effective (merged) values (see §1).
For an **unmanaged seed**: create the `Gardenlet` resource if it does not exist yet (self-upgrade was not enabled, see §2), and drop `seedConfig`.
In both cases, the operator takes over the existing `Seed` resource as is.

**Phase 3 — remove.**
After some releases, maybe 3-6: remove the `ManagedSeed{Set}` API, the `selfUpgrade` chart values, and `seedConfig` together with the `gardenlet`'s `registerSeed` logic.
Only then is the security goal enforced: the `gardenlet` is restricted to the `metadata` and `status` subresources of `Seed`s and may no longer write `Gardenlet.spec`.

Self-deletion (§4) is independent of these phases and can be implemented right away.

## Drawbacks

- Migrating off `ManagedSeed` is a sizable, multi-release effort (see [Caveats](#notesconstraintscaveats) for the surface).
- Operators must order dependent `Gardenlet` and `Seed` updates themselves (see [Update order](#update-order)), whereas today the `gardenlet` applies both together.
- No parent reconciles continuously: a `gardenlet` that breaks its own self-upgrade needs a manual `force-redeploy` (see §2).
- The `GardenletReconciled` condition is replaced by the `kstatus` conditions `Reconciling`, `Stalled`, and `Ready` (see [Update order](#update-order)).

## Notes/Constraints/Caveats

- **`ManagedSeed` machinery is large.** Full removal touches three admission plugins, validation, registry/strategy, defaulting, and the `managedseed` controller. The shared `gardenletdeployer` actuator is reused by the `Gardenlet` path, so it stays. Behavior that looks up `ManagedSeed`s today switches to `Gardenlet`s with `shootRef` — e.g. re-bootstrapping a `gardenlet` whose client certificate expired.
- **`gardenlet` runtime reads of `seedConfig`.** With `seedConfig` gone, the `gardenlet` takes its seed identity from `seedName` and reads runtime spec details from the live `Seed` object rather than its own config.
- **`Seed.spec` changes while the `gardenlet` runs.** Today, `Seed.spec` only changes when the `gardenlet` restarts with a new `seedConfig`. Now the operator can change it at any time, so the `gardenlet` must not capture `Seed.spec` once at startup. Almost all controllers already watch the `Seed` and read it on every reconcile. The exception is the `NetworkPolicy` controller, which is initialized with `seedConfig.spec.networks`: most of these fields are immutable, but `.blockCIDRs` is not, so the controller must read it from the live `Seed`. The startup check of the seed networks against the cluster only reads immutable fields and can keep running once at startup.

## Risks and Mitigations

- **`Seed.spec` changes applied before the `gardenlet` rollout.** Mitigated by documenting the update order; the remaining edge case is accepted (see [Update order](#update-order)).
- **Migration races** between the parent `gardenlet` and the adopting `Gardenlet`. Mitigated by the per-seed, human-driven migration and the orphaning annotation on the `ManagedSeed`.

## Alternatives

- **Keep `ManagedSeed`, fix only the security issue.** Retaining `AllowlistSeedReferences` mitigates reference abuse but leaves two lifecycle models, ongoing allowlist maintenance, and the `gardenlet`'s write access to `Seed.spec` intact.
- **`seedTemplate` in `Gardenlet` with a central controller owning `Seed.spec`.** A controller in `gardener-controller-manager` copies the template into the `Seed`, gated by an update handshake so a `gardenlet` only ever reconciles the spec of its own version and config. Rejected in the TSC meeting: it mixes two concerns in one resource and needs a handshake that cannot cover all edge cases (e.g. crash-looping rollouts), to protect against problems that are largely theoretical.
- **`ManagedSeed` as an orchestrating resource** reconciled by `gardener-controller-manager`, creating a `Gardenlet` and updating the `Seed` only after the `Gardenlet` has rolled out. Gives clear single-purpose resources, but the orchestration is unnecessary once updates are not coordinated, and a new `gardenlet` may still run against the old `Seed.spec`.
