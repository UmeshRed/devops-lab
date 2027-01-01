# Production Best Practices: theory

Combine availability, safe changes, security, capacity, observability, and recovery into an operational workload design.

## Controller and resource model

A reliable service needs enough replicas across meaningful failure domains, well-defined health, bounded resource use, safe rollout behavior, and tested recovery. Kubernetes objects alone do not guarantee application availability.

The important API fields are `probes; topologySpreadConstraints; PDB; rollout strategy; resource requests; RBAC`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
