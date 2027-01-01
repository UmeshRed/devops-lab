# Cluster Autoscaler: lab

Cluster Autoscaler depends on provider-specific node-group integration. Do not run a scale-up exercise against a shared or production cluster. Use a disposable provider sandbox with a documented node-group maximum and cost boundary.

## Read-only investigation

```sh
kubectl config current-context
kubectl get nodes -o wide
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Choose one unschedulable Pod and read its exact scheduler reason with `kubectl describe pod POD -n NAMESPACE`. Classify the cause as capacity, taints, affinity, quota, or storage topology. State whether adding a node could satisfy the constraint.

## Optional provider sandbox

Only when an isolated sandbox is already configured, deploy a workload with realistic requests that exceed current free capacity. Observe scheduler events, autoscaler logs, and provider node-group activity. Remove the workload and verify scale-down behavior against the provider’s safe limits.

## Cleanup

Delete only the lab workload. Do not manually change node-group size or autoscaler configuration as part of this exercise.
