# CronJobs: theory

Create Jobs on a schedule and define how missed or overlapping runs behave.

## Controller and resource model

CronJob scheduling is approximate and can produce duplicate or missed runs. `concurrencyPolicy` governs only Jobs from the same CronJob. Set `timeZone` explicitly when wall-clock interpretation matters.

The important API fields are `schedule; timeZone; concurrencyPolicy; startingDeadlineSeconds; successfulJobsHistoryLimit`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
