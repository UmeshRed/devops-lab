# Troubleshooting

Investigate Kubernetes failures by following evidence across scheduling, container state, networking, storage, and application dependencies.

## Mental model

Start with the user symptom, identify the affected object, inspect status and events, then follow its references to controllers and dependencies. Change one variable after forming a testable hypothesis.

The fields to recognize are `conditions; events; ownerReferences; EndpointSlices; containerStatuses; PVC status`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl get events -A --sort-by=.metadata.creationTimestamp; kubectl describe pod POD -n NAMESPACE; kubectl logs POD -c CONTAINER --previous -n NAMESPACE
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A restart count is not a diagnosis. Previous logs, termination reason, events, probes, resource pressure, and recent rollout changes establish the cause.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

Start with the user symptom, identify the affected object, inspect status and events, then follow its references to controllers and dependencies. Change one variable after forming a testable hypothesis.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Troubleshooting](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
