# Horizontal Pod Autoscaler: real-world use

## Scenario

Unknown metrics or missing requests can prevent a replica recommendation. If HPA owns replicas, avoid manually setting the workload’s replica field.

## Operational design

The HPA controller periodically calculates desired replicas from observed metrics and target values. Resource utilization depends on resource requests; custom metrics require a compatible metrics pipeline.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
