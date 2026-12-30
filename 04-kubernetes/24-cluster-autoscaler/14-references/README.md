# Cluster Autoscaler: References

Cluster Autoscaler changes node group size when Pods cannot be scheduled or nodes are underused. It depends on cloud or infrastructure provider integration and cannot fix every scheduling constraint.

## What to learn here

Use official Kubernetes or project documentation for API behavior and version-specific fields. Record the relevant concepts and verify examples against the cluster version in use.

## Practice and verification

```sh
kubectl get nodes; kubectl describe pod POD; kubectl get events -A --sort-by=.lastTimestamp
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Unschedulable Pods need a reason: capacity, affinity, taints, or storage topology. More nodes will not resolve constraints that new nodes also fail.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
