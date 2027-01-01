# Troubleshooting: real-world use

## Scenario

A restart count is not a diagnosis. Previous logs, termination reason, events, probes, resource pressure, and recent rollout changes establish the cause.

## Operational design

Start with the user symptom, identify the affected object, inspect status and events, then follow its references to controllers and dependencies. Change one variable after forming a testable hypothesis.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
