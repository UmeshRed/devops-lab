# Security Context: real-world use

## Scenario

A Pod can fail to start when an image requires root or a mounted directory is not writable by its configured UID. Inspect events and correct image or volume ownership.

## Operational design

Pod-level settings can establish user, group, and filesystem behavior; container-level settings can set capabilities and privilege escalation. Admission policy, runtime, kernel, and volume driver behavior affect enforcement.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
