# Horizontal Pod Autoscaler

Adjust a workload’s replica count using resource or custom metrics.

## Mental model

The HPA controller periodically calculates desired replicas from observed metrics and target values. Resource utilization depends on resource requests; custom metrics require a compatible metrics pipeline.

The fields to recognize are `scaleTargetRef; minReplicas; maxReplicas; metrics; behavior`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl get hpa -A; kubectl describe hpa NAME -n NAMESPACE; kubectl top pods -n NAMESPACE
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

Unknown metrics or missing requests can prevent a replica recommendation. If HPA owns replicas, avoid manually setting the workload’s replica field.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

The HPA controller periodically calculates desired replicas from observed metrics and target values. Resource utilization depends on resource requests; custom metrics require a compatible metrics pipeline.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Horizontal Pod Autoscaler](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
