# Kubernetes Mutating Admission Policies

This note assumes the [Kubernetes Validating Admission Policies notes](kubernetes-validating-admission-policies.md) as prerequisite background. It accompanies the [comic PDF](kubernetes-mutating-admission-policies.pdf) and follows its sequence from MAP's relationship to VAP through matching, mutation behavior, list handling, and parameterized defaults.

## Mutating admission and the VAP model

Admission runs after authentication and authorization and before Kubernetes stores the object. A `ValidatingAdmissionPolicy` (VAP) checks a request; a `MutatingAdmissionPolicy` (MAP) can change the object before it is stored. MAP expresses mutation logic in CEL inside the API server, avoiding an external webhook for supported use cases. A webhook may still be needed for behavior or data outside the native policy API. MAP uses the same Policy-and-Binding matching model as VAP, but its result is a mutation rather than a validation decision.

A `MutatingAdmissionPolicy` holds the resource criteria and mutation logic. A `MutatingAdmissionPolicyBinding` activates the Policy. Unlike a VAP Binding, a MAP Binding does not choose validation actions.

## Matching requests

The Policy's `spec.matchConstraints` selects candidate resource kinds, versions, and operations. Its `spec.matchConditions` can apply additional CEL filters. The Binding's `spec.matchResources` can narrow the selected request set further. A request must match both the Policy and the Binding, and pass the Policy's match conditions, for that MAP to run.

For example, a Policy can select core `v1` Namespace `CREATE` requests, while a Binding narrows which of those requests it covers. CEL conditions can skip `kube-*` Namespaces and preserve a Namespace that already has an explicit Pod Security `enforce` label. A request that does not match this MAP is skipped by this Policy, not rejected; it continues through the rest of admission and may be affected by other checks.

## MAPs can apply defaults

Defaulting is a canonical use of MAP: provide a value only when an object does not already specify one. The comic illustrates this with Namespace creation: an eligible Namespace without an `enforce` label receives `pod-security.kubernetes.io/enforce=baseline`; an explicitly labeled `restricted` Namespace is preserved, and `kube-*` Namespaces are skipped. This is a default on CREATE, not a guarantee that the label cannot later be changed. Use appropriate authorization and validation controls if the value must be protected on updates.

## Reinvocation and idempotence

The MAP's `reinvocationPolicy` controls whether its mutation may be evaluated again during the same admission evaluation:

- `Never` does not allow a repeat evaluation.
- `IfNeeded` may evaluate the MAP again after a later mutator changes the object.

The comic's controlled example has a webhook add an unrelated annotation after MAP's first pass. The counter showed `1` with `Never` and `2` in the observed `IfNeeded` run. That observed count is not a guarantee. Kubernetes does not promise an exact invocation count or ordering, so inspect the final object and make mutations safe to reapply. Assigning a fixed label value is idempotent; incrementing a counter is not.

## Schema-keyed lists and ApplyConfiguration

`ApplyConfiguration` returns a partial structured object that the API server merges with the request. For a schema-keyed list with mergeable items, it can add a missing item by key, even when the list field is absent. `spec.initContainers` is a list-map keyed by `name`, not a dictionary. In the comic's example, the existing `setup` entry remains while one `mesh-proxy` entry is added. A server-side dry-run also confirmed that an omitted `spec.initContainers` field can be populated while the Pod's required application container remains present.

A same-name item is merged, not automatically protected. If a MAP sets `mesh-proxy` to image `busybox:1.36`, that field can replace an existing `busybox:1.35` value while other fields, such as `command`, remain. Add a presence check if an existing entry must remain untouched. A keyed list is not necessarily mergeable in every case: `spec.imagePullSecrets` is keyed by `name`, but its `LocalObjectReference` item is atomic and an ApplyConfiguration mutation of that item is rejected. Check the item's schema as well as the outer list type.

## Atomic lists and JSON Patch

`spec.tolerations` is an atomic list, so `ApplyConfiguration` cannot merge or replace its items. A JSON Patch must handle an absent field differently from an existing list:

- If `spec.tolerations` is absent, add the field at `/spec/tolerations` with a one-item list.
- If the field exists, including as `[]`, append the item at `/spec/tolerations/-`.

A guard should compare the complete target toleration (`key`, `operator`, `value`, and `effect`). A same-key entry with a different value is not a duplicate and should be preserved alongside the new item; if the exact target already exists, skip the patch.

## Parameterized defaults for multiple environments

One MAP can supply different values to different scopes without duplicating its logic. The Policy declares a `ConfigMap` as its `paramKind` and reads `params.data.default`. Separate Bindings match Namespace labels and reference separate ConfigMaps: the test Binding supplies `baseline`, while the production Binding supplies `restricted`. The same Policy uses the selected value for the Pod Security `enforce` label.

A staging Namespace matches neither Binding, so this Policy does not add an `enforce` label. That does not reject the request or bypass other admission checks. The comic simulates test and production scopes in one shared cluster; it does not represent separate cluster control planes.

## Further reading

- [Mutating Admission Policy, Kubernetes v1.36 reference](https://v1-36.docs.kubernetes.io/docs/reference/access-authn-authz/mutating-admission-policy/)
- [Explore Validating and Mutating Admission Policies, Kubernetes v1.36 tutorial](https://v1-36.docs.kubernetes.io/docs/tutorials/cluster-management/admission-policies/)
- [MutatingAdmissionPolicy API, `admissionregistration.k8s.io/v1`](https://kubernetes.io/docs/reference/kubernetes-api/admissionregistration/mutating-admission-policy-v1/)
- [KEP-3962: Mutating Admission Policies](https://www.kubernetes.dev/resources/keps/3962/)
- [Admission Webhook Good Practices](https://kubernetes.io/docs/concepts/cluster-administration/admission-webhooks-good-practices/)
