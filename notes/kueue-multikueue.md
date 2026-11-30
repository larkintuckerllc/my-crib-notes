# Kueue and MultiKueue: Dispatching Work Across Clusters

This note accompanies the [comic PDF](kueue-multikueue.pdf) and builds on [Kueue: Queues, Quotas, and Workload Admission](kueue-queues-quotas-and-admission.md). Kueue decides when work can be admitted; MultiKueue lets a manager Kueue coordinate work across worker clusters.

## Manager and worker roles

The **manager cluster** is the front door. A user submits a supported workload, such as a Job, to a namespaced `LocalQueue`. That queue points to a cluster-scoped `ClusterQueue`, where manager-side Kueue evaluates workload quota and queue policy.

The manager uses three MultiKueue objects:

- A `MultiKueueCluster` describes a worker connection and its credentials.
- A `MultiKueueConfig` groups the worker clusters available to a dispatch configuration.
- An `AdmissionCheck` uses the MultiKueue controller and refers to a `MultiKueueConfig`. The manager `ClusterQueue` lists the check so it gates admission of workloads using that queue.

In this scenario, Central has separate service and batch paths. `service-cq` is paired with the Service MultiKueue check and worker configuration; `batch-cq` is paired with the Batch check and worker configuration.

Each **worker cluster** runs its own Kueue and admits the remote workload under its own queues and quotas. The workload's namespace and `LocalQueue` name must exist on the worker as well as on the manager. Worker `ClusterQueue` settings are independent and do not need to duplicate the manager's quotas. The manager quota should roughly match the capacity represented by its worker set: too little can underuse workers, while too much can reserve quota for workloads unlikely to be admitted by any worker.

## How a workload is dispatched

1. The workload enters a manager `LocalQueue`. Manager-side Kueue creates and evaluates its `Workload` against the associated `ClusterQueue` quota.
2. If the manager `ClusterQueue` has a MultiKueue `AdmissionCheck`, Kueue reserves the manager quota and the check keeps the workload from final admission until a worker is selected and admits its copy.
3. The MultiKueue controller dispatches the workload to worker cluster or clusters named by the referenced configuration and follows the configured dispatching behavior. In the default `AllAtOnce` mode, it can offer the workload to all configured workers concurrently.
4. A worker's Kueue evaluates the remote workload using that worker's own `LocalQueue`, `ClusterQueue`, and available resources. When a worker admits it, MultiKueue records the chosen cluster, cleans up competing worker Workload copies, and creates the corresponding Job or supported object on the selected worker.
5. MultiKueue synchronizes status with the manager. The worker's Kubernetes scheduler places actual Pods on eligible worker nodes.

MultiKueue coordinates workload dispatch and status. It does not select a particular Kubernetes node, allocate a GCP reservation slot, or delete a VM.

## Cohort borrowing in the scenario

Central's `service-cq` and `batch-cq` can share a Kueue `Cohort`. For the teaching model, Service has nominal quota for ten VM-sized workload equivalents and Batch has nominal quota zero for the same resource and flavor. Batch can borrow up to ten units while Service is not using them, provided the borrowing and lending limits allow it. The zero-quota resource and flavor must still be defined in `batch-cq`.

Kueue quotas represent requested resources, such as CPU and memory, not literal node counts. “Ten nodes” is shorthand here for quota equivalent to ten matching VM-sized workloads. In a real setup, the manager quota should be sized to the workloads and the capacity expected across the worker clusters.

Borrowing alone does not guarantee Service priority. Cross-queue reclamation requires a suitable `reclaimWithinCohort` policy on the ClusterQueue admitting Service work. The default is `Never`. For example, `LowerPriority` allows a higher-priority Service workload to reclaim quota from lower-priority workloads that borrowed from the Cohort.

## Kueue quota and GCP capacity are different

Three resource limits are involved, and they should not be treated as one quota:

- **Kueue quota** controls which workloads the manager admits. Cohort borrowing shares unused logical quota between Central's ClusterQueues.
- **GCP project VM quota** limits VM use in each project. The reservation owner and each consuming project have their own quota requirements.
- **The shared Compute Engine reservation** is the ten-slot pool of matching VM capacity owned by Central and shared with the Service and Batch projects.

The comic's meters use this scenario's values. Initially, Central is `10/10`, Batch is `10/10`, and Service is `0/10`. Evicting a Batch workload releases Kueue quota and removes its Pod, but the Batch VM still occupies its reservation slot and project VM quota; while that VM remains, the meters stay at `10/10`, `10/10`, and `0/10` respectively, and the reservation is still full. GKE Cluster Autoscaler must delete the empty VM before the physical slot is free. Then Central and Batch show `9/10`, Service remains `0/10`, and one of the reservation's ten slots is empty. When a Service VM is created in that slot, the board is full again and the meters read Central `10/10`, Batch `9/10`, Service `1/10`.

MultiKueue does not globally arbitrate the shared GCP reservation. Kueue handles workload admission and quota, MultiKueue coordinates dispatch, and the worker cluster's autoscaler creates or deletes VMs according to schedulable demand and scale-down conditions.

## Implementation details omitted from the comic

For readability, the comic shows only worker-side VMs and Pods, the Central manager resources, and the shared reservation slots. In the investigated Kueue v0.20.3 setup, manager-side objects differ by workload type:

- **Batch Job:** The Job submitted to Central remains the source object and the manager-side point for status visibility. When a worker admits its Workload, MultiKueue creates a corresponding Job copy on that worker, where the Pods actually run; status is synchronized back to the manager.
- **Service Deployment:** The Deployment and ReplicaSet stay on Central. Each replica has a scheduling-gated manager-side Pod and its own Workload. MultiKueue dispatches each Pod workload to the worker, where the actual Pod runs; worker status is reflected on the manager-side Pod for visibility, while that gated Pod does not execute.

The comic omits these manager-side objects for readability. They do not represent additional worker VMs or consume extra reservation slots.

## References

- [Kueue MultiKueue concepts](https://kueue.sigs.k8s.io/docs/concepts/multikueue/)
- [Set up a MultiKueue environment](https://kueue.sigs.k8s.io/docs/tasks/manage/setup_multikueue/)
- [ClusterQueue quotas and borrowing](https://kueue.sigs.k8s.io/docs/concepts/cluster_queue/)
- [Cohorts](https://kueue.sigs.k8s.io/docs/concepts/cohort/)
