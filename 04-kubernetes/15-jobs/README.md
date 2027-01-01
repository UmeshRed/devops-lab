# Jobs

Run finite work until the required number of Pods completes successfully.

## Mental model

A Job controller retries failed Pods according to backoff and completion settings. A process can finish successfully while its side effect was already performed; design work to tolerate duplicate attempts.

The fields to recognize are `completions; parallelism; backoffLimit; activeDeadlineSeconds; ttlSecondsAfterFinished`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl get jobs,pods -n NAMESPACE; kubectl describe job NAME -n NAMESPACE; kubectl logs job/NAME -n NAMESPACE
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A Job with repeated failures may have a bad command, missing input, insufficient permissions, or a resource problem. Inspect Pod logs and Job events.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

A Job controller retries failed Pods according to backoff and completion settings. A process can finish successfully while its side effect was already performed; design work to tolerate duplicate attempts.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Jobs](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
