# DaemonSets: real-world use

## Scenario

A missing Pod on a node may be caused by selectors, taints, resource pressure, or admission policy. Compare eligible nodes with actual DaemonSet Pods.

## Operational design

The DaemonSet controller creates a Pod for every node matching its placement rules. Node selectors, affinity, and tolerations affect eligibility; DaemonSets often need elevated access, so review their privileges closely.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
