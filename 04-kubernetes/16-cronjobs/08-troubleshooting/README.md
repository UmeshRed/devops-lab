# CronJobs: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl get cronjobs,jobs -n NAMESPACE; kubectl describe cronjob NAME -n NAMESPACE; kubectl create job manual-run --from=cronjob/NAME -n NAMESPACE
```

## Topic-specific failure

A schedule is not an exactly-once guarantee. Long jobs with Allow can overlap; Forbid skips a run while the previous one is active. Make the job idempotent.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
