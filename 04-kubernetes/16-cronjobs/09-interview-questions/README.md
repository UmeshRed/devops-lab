# CronJobs: interview questions

## What problem does this resource solve?

Create Jobs on a schedule and define how missed or overlapping runs behave.

## How does Kubernetes implement the desired state?

CronJob scheduling is approximate and can produce duplicate or missed runs. `concurrencyPolicy` governs only Jobs from the same CronJob. Set `timeZone` explicitly when wall-clock interpretation matters.

## Which fields and commands would you inspect first?

Start with `schedule; timeZone; concurrencyPolicy; startingDeadlineSeconds; successfulJobsHistoryLimit` and use: ` kubectl get cronjobs,jobs -n NAMESPACE; kubectl describe cronjob NAME -n NAMESPACE; kubectl create job manual-run --from=cronjob/NAME -n NAMESPACE `

## What is a common failure mode?

A schedule is not an exactly-once guarantee. Long jobs with Allow can overlap; Forbid skips a run while the previous one is active. Make the job idempotent.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
