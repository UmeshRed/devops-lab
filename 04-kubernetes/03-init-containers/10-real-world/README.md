# Init containers: real-world use

## Scenario

A Pod stuck at Init often has a failing command, image pull error, or volume permission problem. Check init-container events and logs before restarting the Pod.

## Operational design

Init containers run sequentially before application containers. A failed init container is retried according to Pod restart behavior; the application does not start until every init container succeeds.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
