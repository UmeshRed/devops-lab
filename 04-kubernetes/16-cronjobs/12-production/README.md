# CronJobs: Production operations

A CronJob creates Jobs on a schedule. Its concurrency policy, missed-run handling, and history limits control overlap and cleanup, but do not provide exactly-once execution.

## What to learn here

Define rollout, monitoring, rollback, capacity, backup or recovery, and access responsibilities. Practice the runbook in a safe environment and record assumptions.

## Practice and verification

```sh
kubectl get cronjobs,jobs; kubectl describe cronjob NAME; kubectl create job --from=cronjob/NAME manual-run
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Treat scheduled work as possibly delayed or repeated. Make each run safe to retry and alert on failures and unusually long active Jobs.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
