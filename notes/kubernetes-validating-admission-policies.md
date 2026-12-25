# Kubernetes Validating Admission Policies

This note accompanies the [comic PDF](kubernetes-validating-admission-policies.pdf).

## Admission webhooks and native policies

Kubernetes admission runs after authentication and authorization and before an object is persisted. Mutating admission can change or default an object; validating admission checks the resulting request and can reject it. Admission webhooks let operators add custom logic, but the API server calls an external service, which must be deployed, operated, and reachable.

Native admission policies cover common use cases inside the API server using Common Expression Language (CEL). They avoid a separate webhook service for supported checks, but do not replace webhooks for every use case. Policy authors still write the logic, and some checks need capabilities beyond the native API.

`ValidatingAdmissionPolicy` (VAP) validates requests. `MutatingAdmissionPolicy` is its newer companion for mutation. This overview focuses on VAP.

## Kubernetes and GKE milestones

| Feature | Kubernetes milestones | GKE availability |
| --- | --- | --- |
| ValidatingAdmissionPolicy | Alpha 1.26, beta 1.28, stable 1.30 | Beta in 1.29 with beta APIs enabled; generally available in 1.30 and later |
| MutatingAdmissionPolicy | Alpha 1.32, beta 1.34, stable 1.36 | Beta in 1.34; generally available in 1.36 and later |

These are separate timelines: upstream Kubernetes maturity and availability in GKE do not necessarily happen in the same release.

## Where native policies stop

A native validation can inspect data already available in the admission request, such as an image reference on an object. It cannot fetch an image's signatures or attestations and verify them against external trust data. Use a webhook or another system when a decision needs external data or behavior beyond the native policy API.

## Matching and validation

A request must match both the Policy's resource criteria and the scope selected by a Binding before that Policy's validations run. The Policy's `matchConstraints` describes candidate resources and operations; the Binding's `matchResources` narrows the requests to which that Binding applies. The effective request set is their intersection.

For example, a validation can require that a Deployment's requested replica count be no more than five:

- An in-scope request for four replicas passes this validation. Passing one policy does not guarantee that the request will pass every other admission check.
- An in-scope request for seven replicas fails the validation. The Binding's configured action determines the result.
- An out-of-scope request is skipped by this Policy. It continues through the rest of admission and may still be affected by other checks.

## Separating reusable logic from scope and action

A `ValidatingAdmissionPolicy` holds the validation logic and the resource criteria. A `ValidatingAdmissionPolicyBinding` connects that Policy to a selected scope and configures `validationActions` for failed validations.

One Policy can be reused with separate Bindings without changing its validation. For example, a lab Binding can use `Warn`, which returns a warning to the request client without denying on behalf of that validation, while a production Binding can use `Deny`, which rejects a request when the validation fails. Other admission checks can still affect a request that receives a warning.

## Fine-grained request targeting with `matchConditions`

A `ValidatingAdmissionPolicy` can define `spec.matchConditions`, CEL expressions for finer-grained request filtering when resource rules and selectors are not specific enough. This field belongs to the Policy, not the Binding. A condition can target additional request details, e.g., caller identity.

The Policy and Binding must match first. Then all `matchConditions` must be true for the Policy's validations to run. If any condition is false, the Policy is skipped; this is not a failed validation, so the Binding's validation action does not apply. Skipping this Policy does not guarantee admission, because other admission checks continue to run.

## Further reading

- [Validating Admission Policy reference](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)
- [Mutating Admission Policy reference](https://kubernetes.io/docs/reference/access-authn-authz/mutating-admission-policy/)
- [KEP-3488: CEL for Admission Control](https://www.kubernetes.dev/resources/keps/3488/)
- [KEP-3962: Mutating Admission Policies](https://www.kubernetes.dev/resources/keps/3962/)
- [GKE 1.29 announcement](https://opensource.googleblog.com/2024/02/kubernetes-129-is-available-in-gke.html) and [GKE 1.30 announcement](https://opensource.googleblog.com/2024/05/kubernetes-130-is-now-available-in-gke.html)
- [GKE release notes](https://docs.cloud.google.com/kubernetes-engine/docs/release-notes)
