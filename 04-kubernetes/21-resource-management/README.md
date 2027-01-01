# Resource Management

Set scheduling requests and runtime limits, then use quotas and observed behavior to manage capacity.

## Mental model

The scheduler places Pods using requests. CPU limits can throttle; memory above a limit can lead to an OOM kill. Namespace quotas and limit ranges constrain aggregate or per-object declarations.

The fields to recognize are `resources.requests; resources.limits; ResourceQuota; LimitRange; QoS class`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl describe pod POD; kubectl top pods -n NAMESPACE; kubectl get resourcequota,limitrange -A
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A Pod can be Pending when requests do not fit; a container can restart after OOM; CPU throttling may increase latency. Use events and metrics to distinguish them.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

The scheduler places Pods using requests. CPU limits can throttle; memory above a limit can lead to an OOM kill. Namespace quotas and limit ranges constrain aggregate or per-object declarations.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Resource Management](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
