# GEP-0076: Image Pull Secret Propagation

## Summary

Gardener and its extensions deploy a large number of container images across seeds and shoots. Operators can already point those pulls at a custom registry through the image vector, but there is no way to hand Gardener credentials for a registry that requires authentication. This proposal closes that gap.

The idea has two halves. First, propagate `kubernetes.io/dockerconfigjson` secrets from the virtual garden cluster down to the places that actually run the affected pods: seed namespaces and, for a controlled subset of credentials, shoot `kube-system`. Second, reference those secrets from the pods automatically, so nobody has to hand-edit pod specs. A new `pullCredentials` field in the image vector records which image uses which secret, and a `gardener-resource-manager` (GRM) mutating webhook does the injection.

An operator registers a pull secret once, in the virtual garden `garden` namespace, picks the target seeds with a label selector, and decides per secret whether it may travel all the way into shoot clusters. Within the seeds it matches, the secret is copied to every Gardener-managed namespace, chosen by namespace role rather than by inspecting which pods happen to use it. It reaches a shoot's `kube-system` only when the operator marks it shoot-eligible.

## Motivation

More and more Gardener installations run in environments where images come from a custom registry: an internal mirror, an air-gapped setup, or an enterprise artifact registry. Some of those registries require authentication, and today Gardener has no way to configure pull credentials for them.

The existing `imageVectorOverwrite` and `componentImageVectorOverwrites` values let operators redirect image pulls to a custom registry, but they carry no credentials. The unstated assumption is that whatever registry you point at can be reached without authenticating. That works for a network-restricted mirror that does not ask for credentials, but it rules out any registry that enforces authenticated access, which is a hard requirement in many enterprise and regulated environments.

The problem shows up at several layers of the stack:

- Gardener components on the seed (etcd-druid, GRM, kube-apiserver, and so on) run as pods on the seed and pull their images from the configured registry.
- System components in shoot `kube-system` (coredns, kube-proxy, node-exporter, …) are deployed into the shoot and pull from that registry too.
- Extension-deployed components (CSI node drivers, cloud-controller-manager, …) may pull from a different registry again, with different credentials.

A few things make this harder than dropping a secret in one namespace:

1. **Propagation depth.** Credentials have to reach the seed *and* the shoot. A single `imagePullSecret` reference in one namespace is not enough; the credential has to exist at every level of the hierarchy that runs an affected pod.

2. **Per-image versus global scoping.** One global credential is often too blunt. In a multi-registry setup, different images may need different secrets (Gardener images from one registry, Kubernetes components from another). The design has to support both a global fallback and per-image scoping, so a pod only carries the credentials its own images actually need.

3. **The tenant security boundary.** Pushing a credential from the Gardener control plane into a shoot crosses into tenant territory. Anything placed in a shoot's `kube-system` is readable by that shoot's cluster administrator, who is the end user. A broad operator credential there would hand the tenant registry access well beyond what they are entitled to pull, which is unacceptable on a multi-tenant seed. Operators must be able to control how far each credential travels, and the design must never force a broad credential into tenant clusters.

4. **Extension image vectors are opaque to Gardener.** Each extension (for example `gardener-extension-provider-aws`) ships its own image vector, independent of Gardener's. Extensions deploy both seed-side components (cloud-controller-manager, CSI controller) and shoot-side components (CSI node DaemonSet, cloud-node-manager, applied into shoot `kube-system` via ManagedResources). When those images come from an authenticated registry, the extension needs its own credentials delivered to the right places. Gardener cannot see the extension's image vector and cannot inject pull secrets for images it does not know about, so coordinating the two needs an explicit contract.

### Goals

- Operators register a pull secret once, in the virtual garden `garden` namespace, and Gardener copies it from there down to the matching seeds and the namespaces on them, with no manual steps per seed or namespace.
- A secret can be scoped to a subset of seeds with a label selector over `Seed` objects, so it only lands where it is actually wanted.
- Each secret says how far it is allowed to travel — seed-only or shoot-eligible — so a broad credential never ends up in a tenant's cluster by accident.
- The secret reaches every Gardener-managed namespace on the matching seeds, picked out by the namespace's `gardener.cloud/role` label rather than by inspecting individual pods:
  - the seed's `garden` namespace,
  - shoot control-plane namespaces,
  - any other seed namespace with a recognized `gardener.cloud/role` (extension and istio namespaces, and so on),
  - and the shoot's `kube-system` - but only for secrets the operator marked shoot-eligible.
- Pods get their `imagePullSecrets` set automatically — Gardener's own components through the GRM webhook, and extension components through the extension contract — so no one has to patch a pod spec by hand.
- Rotation just works: updating the source secret flows through the whole chain on its own.
- The feature is opt-in and has no effect until `pullCredentials` are configured.

### Non-Goals

- **Pull credentials for components that come up before a GRM webhook exists.** Some components must already be running before any gardener-resource-manager — and therefore its injection webhook — is available to mutate them: `gardener-operator`, `gardenlet`, and the GRM pods themselves (a webhook cannot mutate its own pod). Their `imagePullSecrets` cannot be injected by this mechanism and must be set manually by the operator running the landscape, in the Helm chart or deployment values used to bootstrap those components.
- **Credentials for user-managed shoot workloads.** This proposal only covers images that Gardener and its extensions deploy. Injecting operator credentials into arbitrary end-user pods would leak them to tenants; users keep managing their own `imagePullSecrets` for their own workloads.
- **Node-level pulls.** Images the kubelet or container runtime pulls directly (the pause image, `gardener-node-agent`, node-critical DaemonSets) cannot use `imagePullSecrets`, so credentials for them are out of scope. Trusting a private registry's TLS certificate on worker nodes is handled separately via the `caBundle` field in `IMAGEVECTOR_OVERWRITE` ([gardener/gardener#15150](https://github.com/gardener/gardener/pull/15150)).


## Proposal

An operator creates a `kubernetes.io/dockerconfigjson` secret in the virtual garden `garden` namespace, labels it as an image-pull secret, attaches a seed label selector, and sets a propagation scope. From there a chain of controllers carries it down the hierarchy:

1. `gardener-controller-manager` copies the secret into the per-seed `seed-<name>` namespace on the virtual garden, for every seed the selector matches.
2. `gardenlet` copies it into all the Gardener-managed namespaces on the seed: the seed `garden` namespace, extension namespaces, istio namespaces, and shoot control-plane namespaces (see [Target namespace selection](#target-namespace-selection)). The copy is unconditional and does not depend on whether a pod in the namespace references the secret.
3. For each shoot, and only when the secret's scope allows it (`propagation-scope=Shoot`), `gardenlet` builds a ManagedResource that GRM applies into the shoot's `kube-system`.

Which image needs which credential comes from the new `pullCredentials` field in the image vector, which supports a global fallback and per-image overrides. The GRM mutating webhook then injects the resulting `imagePullSecrets` into the pods of Gardener-managed components, firing only in the namespaces the secrets were propagated to.

The whole feature sits behind a feature gate and has no effect until it is explicitly enabled.

### Notes/Constraints/Caveats

A pod's `imagePullSecrets` can only name secrets in the pod's own namespace. That is why the injection webhook is scoped, via a `namespaceSelector`, to exactly the namespaces the propagation controllers deliver to; it never adds a reference in a namespace that has no copy of the secret. Pods elsewhere are left alone, which matches the non-goal on user workloads.

Bootstrap ordering is a genuine limitation. gardenlet is deployed from outside the seed's own machinery (by gardener-operator, by a parent gardenlet for ManagedSeeds, or by a human via the Helm chart), and it is gardenlet that in turn deploys the seed GRM. So gardenlet must pull its image before any seed-side injection exists, and GRM's own pod cannot be mutated by the very webhook it serves. The first-boot images of both therefore cannot rely on injected `imagePullSecrets`; whoever deploys them must make them pullable another way, such as an unauthenticated mirror for those images, credentials carried in the gardenlet chart values, or node-/runtime-level configuration. This proposal documents the limitation rather than solving it.

Copied secrets keep the source secret's name in every destination namespace (see [Naming and conflict handling](#naming-and-conflict-handling)), so references to them stay predictable.

### Risks and Mitigations

The sharpest risk is cross-tenant credential exposure. Any secret in a shoot's `kube-system` is readable by the shoot owner. The mitigation is that propagation into shoots is opt-in per secret through the propagation-scope field: broad operator credentials are marked seed-only and never leave the seed, and only credentials the operator explicitly marks shoot-eligible reach `kube-system`. Those are expected to be narrow and read-only. Delivery is not pod-reference-driven, so a shoot-eligible secret lands in the `kube-system` of every shoot on the matching seeds; operators have to scope shoot-eligible credentials conservatively.

Extension registries are unknown to Gardener. The `pullCredentials` extension point is the answer: each extension declares credentials for its own images and drives injection for its own pods (see [Extension contract](#extension-contract)).

## Design Details

### Secret registration API

A `kubernetes.io/dockerconfigjson` Secret in the virtual garden's `garden` namespace opts in with a label and is configured with annotations:

```yaml
apiVersion: v1
kind: Secret
type: kubernetes.io/dockerconfigjson
metadata:
  name: my-registry-pull-secret
  namespace: garden
  labels:
    gardener.cloud/role: image-pull-secret
  annotations:
    # Label selector over Seed objects (serialized selector). Empty/absent selector
    # is treated as "no seeds" (safe default) — see below.
    image-pull-secret.gardener.cloud/seed-selector: "provider=aws"
    # How far this credential may propagate. Defaults to "Seed" (never enters shoots).
    image-pull-secret.gardener.cloud/propagation-scope: "Seed"   # or "Shoot"
```

- **Opt-in label.** `gardener.cloud/role: image-pull-secret` (a new `GardenRoleImagePullSecret` role constant) is what the propagation controllers and the webhook look for.
- **Seed selection.** A label selector over `Seed` objects rather than a verbatim list of seed names. To target every seed, use a selector that matches all of them.
- **Safe default.** An absent or empty selector resolves to *no* seeds, not all seeds, so a secret whose selector is missing or wrong is propagated nowhere instead of fanning out everywhere by accident.
- **Propagation scope.** The `propagation-scope` annotation is `Seed` (the default) or `Shoot`. Only `Shoot`-scoped secrets are eligible to enter a shoot's `kube-system`.

### Image vector: `pullCredentials` field

`ImageSource` and `Image` gain an optional `PullCredentials` field. It can sit at the top level of an image vector as a global credential, or under an individual image as a per-image override:

```yaml
# Global credential — applies to all images with no per-image override.
pullCredentials:
  type: StaticSecret
  secretName: global-pull-secret

images:
  - name: coredns
    repository: my-registry.example.com/coredns
    pullCredentials:            # per-image override
      type: StaticSecret
      secretName: coredns-pull-secret
```

`StaticSecret`, which references a propagated secret by name, is the only credential type for now; the typed field leaves room for others later. `secretName` references a single dockerconfigjson secret.

The same field works in the component image vector overwrites (`componentImageVectorOverwrites`), so credentials can be attached to the images a specific component pulls:

```yaml
components:
  - name: cloud-controller-manager
    imageVectorOverwrite:
      pullCredentials:
        type: StaticSecret
        secretName: provider-registry-pull-secret
      images:
        - name: cloud-controller-manager
          repository: my-registry.example.com/cloud-controller-manager
```

### Credential resolution (per pod)

A pod's `imagePullSecrets` is a pod-scoped, unordered set, and the kubelet tries every entry against every container image until one works. Kubernetes has no way to say "use secret S only for image X." So a per-image `pullCredentials` entry does not stop the global credential from being tried; what it does is narrow the set of credentials a given pod carries, which limits the damage if that pod is ever compromised.

Injection, whether Gardener does it when constructing a pod or the webhook does it at admission, resolves the set like this:

1. For each container, prefix-match its image against the image vector. The container's effective credential is the matched image's per-image `pullCredentials` if it has one, otherwise the top-level global `pullCredentials`.
2. The pod's `imagePullSecrets` is the union of those effective secret names across all containers, de-duplicated and merged with whatever was already on the pod. Existing references are never removed.

A multi-container pod whose containers resolve to different credentials therefore carries the union of them. If an operator wants a credential exposed to as few pods as possible, the lever is a distinct per-image credential rather than a broad global one.

### Propagation chain

```
virtual garden / garden ns
  [Secret: role=image-pull-secret, seed-selector, propagation-scope]
      │
      │  gardener-controller-manager  (seed-image-pull-secret controller)
      ▼
virtual garden / seed-<name> ns   (for each Seed matching the selector)
      │
      │  gardenlet  (seed image-pull-secret controller)
      ▼
seed cluster / Gardener-managed namespaces (garden, extension ns, istio ns, shoot CP ns)
      │
      │  gardenlet  (only for propagation-scope=Shoot secrets)
      │             ManagedResource "image-pull-secret" (class=nil)
      ▼
shoot cluster / kube-system
```

### gardener-controller-manager: seed image-pull-secret controller

`gardener-controller-manager` runs a dedicated `seed-image-pull-secret` controller that copies image-pull secrets from the `garden` namespace into the per-seed `seed-<name>` namespaces. It watches secrets labeled `gardener.cloud/role=image-pull-secret`, resolves the secret's seed label selector against the registered `Seed` objects, and copies the secret into the `seed-<name>` namespace of every matching seed (removing copies from seeds that no longer match). It also watches `Seed` objects and resyncs periodically, so a newly registered seed that matches an existing selector gets its copies without waiting for the source secret to change.

A dedicated controller is used rather than extending the existing `seed-secrets` controller (`pkg/controllermanager/controller/seed/secrets`), because that controller copies role-labeled secrets to *all* seeds, whereas image-pull secrets must be filtered to the seeds the selector matches.

### gardenlet: seed image-pull-secret controller

This controller watches image-pull-secret Secrets in the `seed-<seedName>` namespace on the virtual garden. It also watches Namespace create and update events in the seed cluster, filtered to those same Gardener-managed namespaces (see [Target namespace selection](#target-namespace-selection)), and resyncs periodically, so a shoot, extension, or istio namespace created after the last secret event still gets a copy.

On each reconcile it fetches the source secret from the virtual garden's `seed-<seedName>` namespace and copies it into the seed's own `garden` namespace and into every shoot control-plane, extension, and istio namespace on the seed. Each copy is an idempotent create-or-update of a `kubernetes.io/dockerconfigjson` Secret carrying the same data and the `gardener.cloud/role: image-pull-secret` label. When the secret is `propagation-scope=Shoot`, it additionally builds a ManagedResource named `image-pull-secret` (with no `spec.class`) that carries the shoot-eligible secrets into the shoot's `kube-system`; seed-scoped secrets are never included, and seed-only namespaces such as istio never take part in this step. When the source is deleted, or a namespace or seed stops matching, the controller removes the copies and deletes the ManagedResource.

Delivery is role-driven and unconditional: a matched secret is copied into every one of those namespaces, whether or not a pod there currently references it. A more selective, pod-reference-driven placement is deliberately left out of this version, because it would mean resolving, per namespace, which images its pods pull and which credentials those map to. Keeping delivery role-driven is simpler to build and to reason about; the cost is unused copies in namespaces that do not need them.

### Target namespace selection

The controller does not take its destination namespaces from the secret. The secret only says which seeds (the seed selector) and whether it may enter shoots (`propagation-scope`). Which namespaces on a seed receive a copy is decided by a fixed set of `gardener.cloud/role` values that identify Gardener-managed namespaces: `shoot` (shoot control-plane namespaces), `extension` (extension namespaces), `istio-system` (the istio control-plane namespace), and `istio-ingress` (all istio ingress-gateway namespaces). The seed's own `garden` namespace is always included as well.

These labels already exist and are applied by whichever component creates the namespace — gardenlet for shoot control-plane namespaces, the `ControllerInstallation` reconciler for extension namespaces, and the istio component for the istio namespaces — so the operator never has to enumerate anything. Every istio ingress variant (default, zonal-HA, and per-exposure-class-handler) carries the same `istio-ingress` role, so one selector covers all of them with no per-zone or per-handler listing.

The controller copies the secret into each matching namespace, creating it if absent and updating it otherwise. It also watches for new namespaces with these roles, so one created later still gets the secret without waiting for the source secret to change.

### GRM mutating webhook: image pull secret injection

Delivering a secret to a namespace is only half the job; each pod still has to reference it in `spec.imagePullSecrets`. A `gardener-resource-manager` mutating webhook does that automatically: when a pod is created, it looks at each container image and, if the image needs a pull secret, adds the matching secret name to the pod. A webhook is the right place for this because many component pods are created indirectly, by Deployments, DaemonSets, or controllers, and admission is the one point that sees all of them.

gardenlet provides the image vector, including its global and per-image `pullCredentials` declarations, to the GRM instances it deploys. That gives the webhook everything it needs to decide which secret an image uses, and keeps the image vector as the single source of truth.

Resolution follows the per-pod rules from [Credential resolution](#credential-resolution-per-pod). For each container the webhook finds the image's entry in the image vector and uses its per-image `pullCredentials.secretName` if it declares one, otherwise the global `pullCredentials.secretName`. The resolved secrets are added to `spec.imagePullSecrets`, leaving existing entries in place. Because the webhook only adds what a pod's own images resolve to, the injected set stays minimal: a pod references just the secrets it needs, not every secret in the namespace. Since `imagePullSecrets` applies to the whole pod, a pod with several containers ends up with all their secrets combined, not one secret isolated per image.

There are two GRM instances, and each injects where it already operates. The seed GRM handles pods in the seed's own namespaces — shoot control-plane, extension, and istio namespaces. The shoot GRM handles pods inside the shoot, notably in `kube-system`.

The webhook is scoped to exactly the namespaces the secrets were delivered to, so it never adds a reference to a secret that is not present. It is active only when `pullCredentials` are configured, so installations that do not use authenticated registries are untouched.

Both webhooks use `failurePolicy: Ignore`. `Fail` is rejected deliberately: on the shoot webhook it would block every `kube-system` pod during a GRM outage and could wedge the shoot. The trade-off is that a pod created while GRM is down is admitted without its `imagePullSecrets`. Since injection happens only at admission, the webhook never re-mutates a running pod, so that pod is fixed the next time it is recreated. The practical consequence is that enabling the feature on an already-running landscape takes full effect only once the affected components roll.

### Extension contract

Extensions own their image vectors and the components they deploy, which has a hard consequence:

> The GRM webhook can only resolve credentials from the image vector it is given, which is Gardener's. Extension images live in the extension's own image vector, so the webhook cannot match them on its own. Gardener's propagation chain still delivers the secret into extension and shoot namespaces; what is missing is the injection of a reference for images Gardener does not know about.

An extension participates in three steps — declare, deliver, inject.

**Declare.** The extension's images that come from an authenticated registry carry `pullCredentials` in the extension's image-vector overwrite (the same `imageVectorOverwrite` the operator already supplies through the extension's deployment configuration). Each such entry must include the redirected `repository`, because that is what injection matches on.

**Deliver.** The operator registers the extension's pull secret in the `garden` namespace like any other image-pull secret. The propagation chain copies it to the extension namespaces on the seed and, for `Shoot`-scoped secrets, into shoot `kube-system`, so it is present wherever the extension's pods run. Nothing extension-specific is needed, and the name to reference is the preserved source name (see [Naming and conflict handling](#naming-and-conflict-handling)).

**Inject**, in one of two ways:

- **(a) Self-injection:** the baseline, and it needs no new Gardener API. `imagePullSecrets` is a standard pod field, so an extension can set it directly on the pods it constructs; some charts already expose it as a value (e.g. provider-aws's `aws-load-balancer-controller`). What each extension must add is the wiring to populate it from an operator-provided secret name — a config field, chart templating, and the value passed through its `ValuesProvider`. This stays fully under the extension's control, which is why it is the recommended default for the initial version.
- **(b) Webhook injection:** the target design, so extensions need no manifest changes. gardenlet already reads each installed extension's `imageVectorOverwrite`. It extracts the declared `pullCredentials` and merges them into the image vector it hands to the GRM instances that admit the extension's pods: the seed GRM for control-plane-namespace components (cloud-controller-manager, CSI controller) and the shoot GRM for `kube-system` components (the CSI node DaemonSet). The webhook then matches the extension image's repository and injects the secret, exactly as it does for Gardener images — with no change to extension charts. This reuses the pattern by which gardenlet already computes and injects values for extensions; the only new piece is aggregating the extensions' `pullCredentials` into the GRM overwrite. Only images whose overwrite entry carries a `repository` can be matched.

Injection for extension images uses path (a) in the initial version. Path (b) is the planned evolution: it removes the per-extension manifest work and depends only on gardenlet aggregating the extensions' declared `pullCredentials`, not on any extension-side change.

### Secret rotation

Rotation is just an update to the source secret. Changing the `dockerconfigjson` in the virtual garden `garden` namespace triggers the `seed-image-pull-secret` controller, which updates every `seed-<name>` copy. gardenlet's controller sees the change and updates the seed-namespace copies and the shoot ManagedResource, and GRM re-applies into `kube-system`. Because pods reference secrets by name, nothing has to restart for the reference to keep working; the kubelet picks up the new contents on the next pull. Components that cache credentials are expected to tolerate rotation the way they already do for other rotated secrets.

### Naming and conflict handling

Copies keep the source secret's name in every destination namespace. Since all source secrets live in the single virtual-garden `garden` namespace, their names are already unique, so two different sources cannot collide in a destination. Keeping the name is what makes references predictable: both the GRM webhook and the extension self-injection path (see [Extension contract](#extension-contract)) refer to the secret by the name the operator registered, with no translation step.

Ownership is tracked with labels and annotations that identify the managing controller and the source secret, so a controller only ever updates or deletes copies it owns. If a destination namespace already holds a secret of the same name that this chain does not own, the controller leaves it alone and emits a warning event, so it can never clobber something unrelated.
