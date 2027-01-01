# Jobs: theory

Run finite work until the required number of Pods completes successfully.

## Controller and resource model

A Job controller retries failed Pods according to backoff and completion settings. A process can finish successfully while its side effect was already performed; design work to tolerate duplicate attempts.

The important API fields are `completions; parallelism; backoffLimit; activeDeadlineSeconds; ttlSecondsAfterFinished`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
