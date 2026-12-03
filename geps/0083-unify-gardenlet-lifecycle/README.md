# GEP-0083: Unify `gardenlet` Lifecycle

## Summary

This GEP proposes to extend the existing `Gardenlet` resource (`seedmanagement.gardener.cloud`) with a `shootRef` field so it can also represent managed seeds, making it the single API for deploying and upgrading all `gardenlet`s.
The `ManagedSeed{Set}` APIs are deprecated and eventually removed.

In the same effort, `gardenlet`s stop registering their own `Seed` resource at startup.
A central controller part of `gardener-controller-manager` takes over authorship of `Seed` based on the `seedTemplate` in the `Gardenlet` resource, and the `gardenlet`'s authorization is narrowed so it may no longer write `Seed.spec`.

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

### Goals

- Make self-upgrade (and thus the `Gardenlet` resource) mandatory for unmanaged seeds too — it already is for self-hosted shoots — rather than the opt-in it is today. This makes the `Gardenlet` resource the single source of truth for a `gardenlet`'s deployment: the self-upgrade controller continuously reconciles the running deployment to match it, so lifecycle management flows through the resource rather than through ad-hoc, out-of-band `helm` operations. The single lifecycle API only works if the resource universally exists.
- Represent managed seeds via the `Gardenlet` resource with a new `shootRef` field.
- Deprecate and eventually remove the `ManagedSeed` API (and the `ManagedSeedSet` API as well — already planned for removal, see [hackathon#52](https://github.com/gardener/hackathon/issues/52)).
- Remove the `gardenlet`'s ability to author its own `Seed` desired state; forbid it from creating `Seed`s or changing `Seed.spec`, while keeping metadata and status writable.
- Move authorship of the desired `SeedSpec` to a central, higher-trust controller.
- Drop the seed template (`seedConfig`) from `GardenletConfiguration` — the `gardenlet`'s component config no longer carries a `Seed` template; the desired state lives in a dedicated `Gardenlet.spec.seedTemplate` field instead.
- Unify the "initial deployment by a parent, self-upgrade thereafter" model across all seed kinds, including jittered self-upgrades.

### Non-Goals

- Changing how the `gardenlet` reports `Seed.status` (health, capacity, conditions) — that stays in the `gardenlet`.
- Changing the TLS bootstrapping mechanism.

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
  seedTemplate: { ... }  # new, Seed metadata + spec (desired state, see §3) — top-level, owned centrally
  deployment: { ... }
  config:
    apiVersion: gardenlet.config.gardener.cloud/v1alpha1
    kind: GardenletConfiguration
    # no seedConfig anymore (see §3)
```

`shootRef` is the explicit link from a `Gardenlet` to the `Shoot` it runs in.
It is a `LocalObjectReference`, so the referenced `Shoot` always lives in the `garden` namespace alongside the `Gardenlet` — as today, this GEP does not change it.
It is set in two cases, replacing today's two implicit conventions:

- **Managed seed** → `shootRef` set *and* a `Seed` is registered. The *parent* `gardenlet` (responsible for the shoot's seed) performs the **initial** deployment of the child `gardenlet` into the shoot cluster via the existing `gardenletdeployer` actuator, then stops — mirroring what `gardener-operator` already does for unmanaged seeds. Subsequent upgrades are self-upgrades. (Today: the separate `ManagedSeed` API.)
- **Self-hosted shoot** → `shootRef` set and *no* `Seed` is registered (`seedTemplate` is `nil`). (Today: matched via a `self-hosted-shoot-` name prefix in `IsResponsibleForSelfHostedShoot`.) `shootRef`/`seedTemplate` now carry the semantics, so no code parses the name. The prefix is still required for shoot `gardenlet`s: seed `gardenlet`s rely on the resource name equalling the `Seed` name (~24 call sites), and promotion needs a seed *and* a shoot `Gardenlet` for the same `Shoot`, so the shoot one must use a different name. Validation enforces it — `self-hosted-shoot-<shoot-name>` when `seedTemplate` is `nil`, forbidden otherwise.
- **Unmanaged seed** → `shootRef` absent; a `Seed` is registered. Unchanged.

The admission restriction that currently rejects `Gardenlet` resources for managed seeds is lifted for the `shootRef` case.

The `bootstrap` and `mergeWithParent` fields of `ManagedSeed.spec.gardenlet` are **not** carried over.
`bootstrap` is obsolete now that a virtual garden always exists and bootstrap tokens can be used uniformly (`gardener-operator` is THE deployment model for Gardener).
`mergeWithParent` is effectively always `true` in practice. Dropping both keeps the `Gardenlet` API lean.

> [!NOTE]
> Whether a `Seed` is registered is determined by the presence of `seedTemplate`, **not** by whether the referenced `Shoot` is self-hosted: a `Gardenlet` with `seedTemplate` registers a `Seed` (it is a *seed* `gardenlet`); one without does not (it is a *shoot* `gardenlet`).
> The distinction matters because a self-hosted shoot can itself be promoted to a seed — see below.

> [!NOTE]
> **Promoting a self-hosted shoot to a seed.**
> The cluster's own shoot `gardenlet` keeps its `Gardenlet` resource unchanged (no `seedTemplate`, no `Seed`).
> Promotion adds a *second* `Gardenlet` resource — the seed `gardenlet` — referencing the same `Shoot` and carrying a `seedTemplate`.
> The shoot `gardenlet` performs the initial deployment of the seed `gardenlet`; afterwards the seed `gardenlet` self-upgrades. (Today this is done via a `ManagedSeed`.)

### 2. Mandatory self-upgrade, unified with jitter

Self-upgrade becomes mandatory for unmanaged seeds as well — self-hosted shoots already have it — so that every `gardenlet` always has a `Gardenlet` resource.
The opt-in `selfUpgrade` chart values and the `gardenlet-selfupgrade-config` `ConfigMap` indirection are removed; the resource is created unconditionally.
This is a precondition for §3 — the central controller can only own `Seed.spec` from `seedTemplate` if the `Gardenlet` resource reliably exists.

All `gardenlet`s converge on: *parent deploys once, `gardenlet` self-upgrades thereafter.*
For unmanaged seeds the "parent" is `gardener-operator`; for managed seeds it is the `gardenlet` hosting the shoots control plane; for self-hosted shoots the "parent" is the `gardenadm connect` call.

One special case persists for unmanaged seeds, as today: if the seed cluster is not network-reachable from `gardener-operator`, the `gardenlet` Helm chart is deployed into the seed manually, once (by a person or by some external automation).
From then on, the mandatory self-upgrade mechanism takes over — the `Gardenlet` resource is created and the `gardenlet`'s lifecycle is managed centrally from the garden cluster via that resource.
The initial deployer differs (`gardener-operator` vs. a manual/out-of-band deployment); the steady state does not.

> [!IMPORTANT]
> Besides deploying the `gardenlet` Helm chart into the seed cluster, this manual deployment must also create the `Gardenlet` resource in the garden cluster.
> The `gardenlet` will no longer be able to self-create it via today's `gardenlet-selfupgrade-config` `ConfigMap` indirection.

The self-upgrade controller re-applies the Helm chart idempotently each `SyncPeriod`.
Today it has **no jitter** — only the `ManagedSeed` controller staggers work: the parent `gardenlet` delays each `ManagedSeed` reconciliation by a random offset within a configurable window (default `SyncJitterPeriod` `5m`), so that managed seed upgrades do *not* all hit `gardener-apiserver` at the same instant.
In the new model, there is no parent doing this centrally; instead each `gardenlet` jitters its *own* self-upgrade — it independently draws a random delay within the configurable window before (re-)applying its chart.
The staggering is thus decentralized across the fleet rather than orchestrated by a parent, but the net effect is the same as today: upgrades spread evenly over the window instead of thundering in together.

### 3. Central ownership of the `Seed` desired state

A new controller in `gardener-controller-manager` watches `Gardenlet` resources and reconciles the corresponding `Seed` desired state from `Gardenlet.spec.seedTemplate`.
The `gardenlet` no longer writes `Seed.spec` at startup (its startup step is reduced to the [update handshake](#the-update-handshake) below).

- It creates the `Seed` if absent and reconciles its desired state — `.spec` *and* the metadata (labels, annotations) carried in `seedTemplate` — when they change. It never touches `Seed.status`.
- The `gardenlet` loses the ability to **create** `Seed`s and to modify `Seed.spec`; it may still update `Seed` metadata and `status` (it sets operational labels/annotations and finalizers at runtime). This is enforced structurally via a new `metadata` subresource — see [Restricting `gardenlet` to metadata and status](#restricting-gardenlet-to-metadata-and-status) — not by diffing spec on admission.
- Correspondingly, the `gardenlet` is not granted write access to `Gardenlet` resources — otherwise it could reintroduce the same escalation through `Gardenlet.spec.seedTemplate`. Authorship stays with the deployer (`gardener-operator`, parent `gardenlet`) and the central controller.
- The seed template (`seedConfig`) is removed from `GardenletConfiguration`. The `gardenlet` no longer carries a `Seed` template in its own config; where it reads `SeedConfig.Spec` today (runtime decisions), it reads the live `Seed` object it already watches. Its seed identity (today `SeedConfig.Name`, used ~24×) is the `Gardenlet` resource name, which already equals the `Seed` name (§1).
- With self-registration gone, the `AllowlistSeedReferences` mitigation becomes unnecessary and can be retired.

Because self-upgrades are jittered (§2), an old `gardenlet` can keep running for a while after a new `seedTemplate` is committed.
To prevent it from reconciling a spec written for a newer deployment (version or config), spec application is gated by an **update handshake** between the gardenlet and the controller — see [Design Details](#design-details).

> [!IMPORTANT]
> There is **no precedent** for a central controller authoring the `Seed` desired state — today every path (operator-deployed, self-upgrade, `ManagedSeed`) ends with the `gardenlet` self-registering its own `Seed`.
> This is the genuinely new architectural concern in this GEP.

### 4. Deletion

Today, teardown is orchestrated differently per kind: for managed seeds the parent `gardenlet` deletes the `Seed`, waits for the child `gardenlet` to clean it up, then removes the child `gardenlet` and the `garden` namespace from the shoot; for unmanaged seeds it is a manual operator task (delete `Seed`, then the `gardenlet` deployment).
Since the new model has the parent step back after the initial deployment (§2), no parent is watching at steady state to drive teardown — so deletion is unified into a single **self-deletion** flow that works for both kinds.

Deleting the `Seed` is the trigger (as today).
The in-cluster `gardenlet` drains and cleans up the `Seed` exactly as it does today, and then — this is the new part — deletes **its own** deployment and the `garden` namespace in its hosting cluster.
This is the tail of today's `gardenletdeployer.Actuator.Delete` (`deleteGardenlet` + `deleteGardenNamespace`), relocated from the parent to the `gardenlet` itself.
The `Gardenlet` resource needs no explicit cleanup: it carries a controlling owner reference to its `Seed` ([gardener#16441](https://github.com/gardener/gardener/pull/16441)), so it is garbage-collected automatically once the `Seed` is gone.

This also removes the garden-reachability constraint that the parent/operator-driven variant would have: the `gardenlet` reaps itself from *inside* its hosting cluster, so the non-network-reachable unmanaged seed (§2) needs no special teardown path.

> [!IMPORTANT]
> Self-deletion is the classic "who turns out the last light" problem: the `gardenlet` is deleting the very deployment it runs in.
> The delete of the deployment and `garden` namespace must be issued such that it completes without a surviving watcher to confirm it — the exact ordering (e.g. deleting the namespace last and relying on garbage collection to reap the terminating pod) is settled during design.

## Design Details

### API change

```go
// GardenletSpec (pkg/apis/seedmanagement/types_gardenlet.go)
type GardenletSpec struct {
    Deployment          GardenletSelfDeployment
    Config              runtime.Object
    KubeconfigSecretRef *corev1.LocalObjectReference

    // ShootRef references the Shoot the gardenlet runs in. It is set for managed
    // seeds and for self-hosted shoots, replacing the former name-prefix convention.
    // +optional
    ShootRef *corev1.LocalObjectReference

    // SeedTemplate is the desired Seed metadata and spec, owned by the central
    // controller. Moved here from GardenletConfiguration.seedConfig.
    // +optional
    SeedTemplate *gardencorev1beta1.SeedTemplate
}
```

`SeedConfig` is removed from `GardenletConfiguration`.
The `bootstrap` and `mergeWithParent` fields of `ManagedSeed.spec.gardenlet` are not ported (see §1).

### `Seed` desired-state controller

- **Watches:** `Gardenlet`.
- **Writes:** the `Seed` desired state — `.spec` and the metadata — from `Gardenlet.spec.seedTemplate` (the core `SeedTemplate`, i.e. metadata + spec). Never `Seed.status`.
- **Placement:** `gardener-controller-manager` is the natural host. `Seed` is a garden-API resource whose *ongoing* reconciliation already lives there — the existing `seed` controller handles its secrets, references, and lifecycle, and both `Gardenlet` and `Seed` are garden-cluster resources it reconciles directly. Owning the `Seed` desired state is the same kind of work. `gardener-operator`, by contrast, manages the *garden cluster itself* (the `Garden` resource and its control plane) and touches `gardenlet`s only for the **initial** deployment — it deliberately steps back afterwards. Making it the continuous, per-seed `Seed.spec` owner would pull it into steady-state reconciliation outside its scope and split `Seed` ownership across two components. The deciding factor is the *role* each component plays — not where it runs — and owning the `Seed` desired state sits squarely in `gardener-controller-manager`'s.

### Restricting `gardenlet` to metadata and status

Once the central controller owns `Seed.spec`, the `gardenlet` must be prevented from writing it.
The first attempt at a general spec-immutability guard — [PR #15764](https://github.com/gardener/gardener/pull/15764), which rejected `.spec` modifications on UPDATE in the `seed-restriction` and `shoot-restriction` admission handlers — had to be reverted for `Shoot`s ([PR #15974](https://github.com/gardener/gardener/pull/15974)): mutating webhooks and API defaulting change `.spec` fields *before* the object reaches the handler, so the deep-equal comparison produced false positives and broke reconciliations ([issue #15992](https://github.com/gardener/gardener/issues/15992)).
Detecting illegitimate spec writes after the fact is fragile.

Instead, we make the restriction **structural** by introducing a new `metadata` subresource (e.g. `seeds/metadata`, `shoots/metadata`), analogous to the existing `status` subresource.
Carving write access to parts of an object into subresources is a well-established Kubernetes pattern — besides `status`, core Kubernetes exposes `scale` (on `Deployment`/`StatefulSet`), `finalize` (on `Namespace`), and `approval` (on `CertificateSigningRequest`), each scoped to a specific slice of the object. A `metadata` subresource is a natural addition to that family, not an esoteric construct.
Just as `status` can only write `.status`, the `metadata` subresource can only write object metadata — the entire `metav1.ObjectMeta` (labels, annotations, finalizers, `ownerReferences`, and any field added to it in the future), never `.spec`.
The `gardenlet` is switched to perform all its metadata mutations through this subresource for every resource it reconciles, and the `Seed`/`Shoot` authorizers grant it only the `status` and `metadata` subresources — never `update`/`patch`/`create` on the resource itself.
With no permission to write the main resource, the `gardenlet` *cannot* change `.spec` at all — there is nothing to diff and no false positives.

This generalizes beyond `Seed`: it is the mechanism tracked by [issue #15992](https://github.com/gardener/gardener/issues/15992) to re-establish spec-immutability for `gardenlet`-initiated `Shoot` updates as well, and it is a prerequisite for this GEP's security goal.

### The update handshake

Today, the `gardenlet` writes its own `Seed.spec` and then reconciles it, so it always reconciles a spec compatible with its own code.
Moving spec ownership to the central controller breaks that coupling: an operator may bump `Gardenlet.spec` (chart/image *and* `config`) together with a `seedTemplate` field, the controller would apply the new spec immediately, but the old `gardenlet` keeps running until its (jittered, possibly hours-long) self-upgrade — and would reconcile a spec written for its successor.
Invariant to preserve: **a `gardenlet` only ever reconciles a `Seed.spec` applied for its own running deployment — version *and* config.**
`config` matters as much as the image: e.g. adding an `exposureClassHandler` to `.spec.config` and a matching label to `seedTemplate` — the label must only land once the `gardenlet` runs the config that knows the handler, which requires a restart.

Because both chart/image and `config` live under `.spec`, any such change bumps `Gardenlet.metadata.generation`.
So the handshake is the standard `observedGeneration` pattern, no `Seed` annotations:

- A running `gardenlet` pod is pinned to the image and `config` it was rolled out with: the image is fixed in its pod template, and the `config` is mounted from an immutable, content-hashed `ConfigMap` referenced by that same pod template. A restart re-runs the *same* pod template, so it re-mounts the *same* `config` and re-pulls the *same* image — the running deployment is stable across restarts, independent of any newer `Gardenlet.spec`.
- The `gardenlet` has no inherent knowledge of the `metadata.generation` that produced its pod — generation is not otherwise part of the deployment. So the self-upgrade reconciler stamps it in: when it renders the chart for generation `N`, it injects `N` (e.g. as an environment variable on the container) into the pod template, alongside the image and `config`. Because the whole pod template rolls out atomically and freezes into that `ReplicaSet`, the running `gardenlet` reads `N` back at startup and reports it in `Gardenlet.status.observedGeneration` — "this is the generation I am actually running", regardless of whether the change was to the image, the `config`, or both.
- The controller applies `seedTemplate` to `Seed.spec` only when `status.observedGeneration == metadata.generation`; otherwise it holds the change until the `gardenlet` has self-upgraded, restarted, and caught up.

> [!IMPORTANT]
> This changes today's semantics. The self-upgrade reconciler currently sets `observedGeneration = metadata.generation` at the *start* of each reconcile, i.e. on mere observation, before the chart is (re-)applied. A running `gardenlet` would then advance `observedGeneration` to a spec it has not yet restarted onto, and the gate would be a no-op. Instead, `observedGeneration` must reflect the generation stamped into the running pod template, so it only advances once the new pod is actually running — and, crucially, it does *not* advance if a new `ReplicaSet` is created but its rollout is stuck (e.g. an unschedulable or crash-looping pod), because the old pod keeps running the old generation even across restarts.

This covers config and chart/image uniformly and keeps the state on `Gardenlet.status`, which the `gardenlet` already owns.
It is idempotent: `observedGeneration` is a function of the running deployment, so crashes, repeated reconciles, and rapid successive updates all converge once a pod stamped with the current generation is actually running.
It is deliberately conservative: a `seedTemplate`-only edit also bumps `metadata.generation`, so it too waits for the next (jittered) self-upgrade restart rather than applying at once — acceptable, as such edits are rare and not latency-critical, and it avoids tracking per-field applied state.

### Jitter

Each `gardenlet` jitters its own self-upgrade: on every sync it computes a random delay within a configurable window before (re-)applying its chart.
This replaces today's parent-driven staggering with a decentralized equivalent — no central component coordinates the fleet, yet upgrades still spread evenly over the window.
Newly created resources reconcile immediately (no jitter on first deployment), and spec-driven changes are not delayed; only the periodic self-upgrade re-applies are jittered.

### Migration

Nothing is auto-created or auto-converted: hands-off conversion across the many deployment setups is where the traps hide.
Instead, migration is a conscious, per-seed operator task, gated by a feature-gate annotation on each `Gardenlet` (e.g. `alpha.featuregates.shoot.gardener.cloud/seed-ownership`) that opts that one seed into central ownership.
Per-`Gardenlet` granularity lets an operator migrate and observe one seed at a time rather than flipping a whole landscape at once.

**Phase 1 — deprecate and introduce (opt-in).**
Deprecate the `ManagedSeed{Set}` API and `seedConfig` in `GardenletConfiguration`.
Add the central `Seed`-ownership controller to `gardener-controller-manager`, active only for `Gardenlet`s carrying the opt-in annotation.
When active for a seed, the controller **adopts the existing `Seed`** (authored by the running `gardenlet`) rather than creating one, and the `gardenlet` stops honoring `seedConfig` — the two switch together, so the two never both author `Seed.spec`.

**Phase 2 — migrate (per seed, human-driven).**
For a **managed seed**: delete the `ManagedSeed` *without* triggering teardown — removing its finalizer makes the parent `gardenlet`'s controller skip the delete flow entirely (it already no-ops on a missing finalizer), leaving the child `gardenlet`, its `Seed`, and the `garden` namespace running untouched.
Then create a `Gardenlet` with `shootRef` + `seedTemplate` and the opt-in annotation to adopt the running `gardenlet`; self-upgrade takes over.
For an **unmanaged seed**: set the opt-in annotation and stop setting `seedConfig`.
From the operator's view this is close to today's experience — child-`gardenlet` self-upgrades simply start working.

**Phase 3 — remove.**
After some releases, maybe 3-6: remove the `ManagedSeed{Set}` API, make central ownership the default (drop the opt-in annotation), and remove `seedConfig` from the API together with the `gardenlet`'s self-registration/startup `registerSeed` logic.

## Drawbacks

- Migrating off `ManagedSeed` is a sizable, multi-release effort (see [Caveats](#notesconstraintscaveats) for the surface).
- The update handshake changes the semantics of the existing `Gardenlet.status.observedGeneration` field — it must reflect the generation the running pod was rolled out with, not the generation last observed by the reconciler (see [the update handshake](#the-update-handshake)).

## Notes/Constraints/Caveats

- **`ManagedSeed` machinery is large.** Full removal touches three admission plugins, validation, registry/strategy, defaulting, and the `managedseed` controller. The shared `gardenletdeployer` actuator is reused by the `Gardenlet` path, so it stays.
- **`gardenlet` runtime reads of the seed template.** With `seedConfig` gone from `GardenletConfiguration`, the `gardenlet` takes its seed identity (today `SeedConfig.Name`) from the `Gardenlet` resource name, and reads runtime spec details from the live `Seed` object rather than its own config. The initial-bootstrap flow is reworked so the `gardenlet` no longer authors the `Seed`.

## Risks and Mitigations

- **Central controller as a new failure domain.** It gates `Seed` creation and every `seedTemplate` rollout — an unavailable controller stalls them. The `gardenlet` itself does *not* block: it runs its last-known-good `Seed.spec` and reports `observedGeneration`; only the propagation of a *new* `seedTemplate` waits. Mitigate by keeping the controller's logic minimal (spec copy from `seedTemplate`) and idempotent, and surfacing failures on the `Gardenlet` status.
- **Migration races** between the converter, the parent `gardenlet`, and the new `Seed` desired-state owner. Mitigate with a phased, feature-gated rollout, converting resources before disabling the `gardenlet`'s self-registration of `Seed.spec`.

## Alternatives

- **Keep `ManagedSeed`, fix only the security issue.** Retaining `AllowlistSeedReferences` mitigates reference abuse but leaves two lifecycle models, ongoing allowlist maintenance, and the `gardenlet`'s write access to `Seed.spec` intact.
- **`gardener-operator` as the `Seed.spec` owner** instead of `gardener-controller-manager`. Viable (operator already owns the initial `Gardenlet` deployment), but it manages the garden cluster itself and intentionally only bootstraps `gardenlet`s; continuous per-seed `Seed.spec` reconciliation belongs with `gardener-controller-manager`, where `Seed` lifecycle already lives.
