# ReplicaSets: real-world use

## Scenario

Manually changing a Deployment-owned ReplicaSet is temporary because the Deployment may reconcile from its Pod template. Change the Deployment instead.

## Operational design

The ReplicaSet controller compares desired replicas with selected Pods and creates or deletes Pods to close the gap. A Deployment owns ReplicaSets during rollout and rollback.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
