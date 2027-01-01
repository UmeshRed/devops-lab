# CronJobs: real-world use

## Scenario

A schedule is not an exactly-once guarantee. Long jobs with Allow can overlap; Forbid skips a run while the previous one is active. Make the job idempotent.

## Operational design

CronJob scheduling is approximate and can produce duplicate or missed runs. `concurrencyPolicy` governs only Jobs from the same CronJob. Set `timeZone` explicitly when wall-clock interpretation matters.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
