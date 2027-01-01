# Production Best Practices: real-world use

## Scenario

A PodDisruptionBudget covers some voluntary disruptions, not node failures or application correctness. Replicas on one failure domain still share risk.

## Operational design

A reliable service needs enough replicas across meaningful failure domains, well-defined health, bounded resource use, safe rollout behavior, and tested recovery. Kubernetes objects alone do not guarantee application availability.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
