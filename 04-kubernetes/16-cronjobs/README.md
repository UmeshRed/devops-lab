# CronJobs

Create Jobs on a schedule and define how missed or overlapping runs behave.

## Mental model

CronJob scheduling is approximate and can produce duplicate or missed runs. `concurrencyPolicy` governs only Jobs from the same CronJob. Set `timeZone` explicitly when wall-clock interpretation matters.

The fields to recognize are `schedule; timeZone; concurrencyPolicy; startingDeadlineSeconds; successfulJobsHistoryLimit`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl get cronjobs,jobs -n NAMESPACE; kubectl describe cronjob NAME -n NAMESPACE; kubectl create job manual-run --from=cronjob/NAME -n NAMESPACE
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A schedule is not an exactly-once guarantee. Long jobs with Allow can overlap; Forbid skips a run while the previous one is active. Make the job idempotent.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

CronJob scheduling is approximate and can produce duplicate or missed runs. `concurrencyPolicy` governs only Jobs from the same CronJob. Set `timeZone` explicitly when wall-clock interpretation matters.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [CronJobs](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
