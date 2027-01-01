# Cluster Autoscaler: real-world use

## Scenario

Adding nodes cannot fix a selector, taint, quota, topology, or storage constraint that the new nodes also fail. Read the scheduler’s exact reason first.

## Operational design

Cluster Autoscaler integrates with a supported cloud or infrastructure node group. It responds to unschedulable Pods and scale-down candidates, subject to constraints such as PDBs, local storage, affinity, and provider limits.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
