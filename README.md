# My Crib Notes

A collection of visual and written crib notes. Each topic pairs a cartoon-style overview with a concise technical reference.

## Key-Based Container Image Signing

Key-based container image signing uses a publisher’s private key to sign a digest that identifies the exact image. The resulting signature is stored separately from the image in the registry and associated with that digest. Before deployment, a verifier checks the signature with a trusted matching public key and confirms that the digest corresponds to the image being considered; only images that pass
verification and the applicable deployment policy proceed.

- [Cartoon (PDF)](notes/key-based-container-image-signing.pdf)
- [Written notes (Markdown)](notes/key-based-container-image-signing.md)

## Mutual TLS Authentication (mTLS)

Mutual TLS extends TLS by having both the client and server authenticate each other with certificates and prove control of their corresponding private keys. TLS protects the connection, while authorization policy separately determines what each authenticated identity may access.

- [Cartoon (PDF)](notes/mutual-tls-authentication.pdf)
- [Written notes (Markdown)](notes/mutual-tls-authentication.md)

## GKE Workload Identity: One Workload, Two Identity Jobs

This cartoon contrasts Workload Identity Federation for Google Cloud API access with Managed Workload Identities for workload-to-workload mTLS. The Mutual TLS Authentication cartoon or written notes are prerequisites.

- [Cartoon (PDF)](notes/gke-workload-identity.pdf)
- [Written notes (Markdown)](notes/gke-workload-identity.md)

## Kubernetes API Versioning

A Kubernetes object can have several API representations. Starting with a seemingly missing HPA setting, this overview explores served, preferred, and storage versions, then applies the same ideas to External Secrets custom resource definitions.

- [Cartoon (PDF)](notes/kubernetes-api-versioning.pdf)
- [Written notes (Markdown)](notes/kubernetes-api-versioning.md)

## Kueue: Queues, Quotas, and Workload Admission

Kueue decides when workloads can be admitted based on queue policy and resource quota; the Kubernetes scheduler places admitted Pods. This overview follows LocalQueues and ClusterQueues through quota sharing, Cohorts, priority, ResourceFlavors, and Deployment Pods.

- [Cartoon (PDF)](notes/kueue-queues-quotas-and-admission.pdf)
- [Written notes (Markdown)](notes/kueue-queues-quotas-and-admission.md)

## Kueue MultiKueue

This note builds on the Kueue cartoon and written notes above, then explains how Kueue dispatches workloads across manager and worker clusters.

- [Cartoon (PDF)](notes/kueue-multikueue.pdf)
- [Written notes (Markdown)](notes/kueue-multikueue.md)

## GKE Workload Class Controller

A PodDisruptionBudget limits how many Pods can be disrupted. A WorkloadClass can also set a maintenance window, and a cluster guardrail can limit how long the class defers maintenance.

- [Cartoon (PDF)](notes/gke-workload-class-controller.pdf)
- [Written notes (Markdown)](notes/gke-workload-class-controller.md)

## Kubernetes Validating Admission Policies

This comic introduces native validating admission policies, their matching and validation flow, and how a Policy can be reused through Bindings.

- [Cartoon (PDF)](notes/kubernetes-validating-admission-policies.pdf)
- [Written notes (Markdown)](notes/kubernetes-validating-admission-policies.md)

## Kubernetes Mutating Admission Policies

This comic introduces MAP matching, mutation and reinvocation, list patch behavior, and parameterized defaults for multiple environments.

- [Cartoon (PDF)](notes/kubernetes-mutating-admission-policies.pdf)
- [Written notes (Markdown)](notes/kubernetes-mutating-admission-policies.md)
