# RBAC: real-world use

## Scenario

Granting list or watch on Secrets exposes their contents. Broad wildcards and ClusterRoleBindings often exceed the workload’s needs.

## Operational design

A Role grants verbs on resources inside one namespace. A ClusterRole can describe cluster-scoped or reusable permissions. Bindings attach those permissions to subjects; a ClusterRoleBinding is cluster-wide.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
