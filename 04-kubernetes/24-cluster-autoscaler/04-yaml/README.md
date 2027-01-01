# Cluster Autoscaler: configuration and provider boundary

Cluster Autoscaler has no single portable Kubernetes manifest. Its deployment, permissions, node-group discovery, and scaling settings are tied to a cloud or infrastructure provider and the cluster installation. Use the configuration reference matching the installed release and provider.

## Workload-side YAML that creates scale-up demand

A Pod can become unschedulable when its resource requests do not fit available nodes. Set requests from measurements; do not inflate them just to force a scaling event. For a safe test, use an isolated node group with a documented maximum and cost boundary.

## Inspect before changing autoscaler settings

```sh
kubectl describe pod POD
kubectl get nodes -L topology.kubernetes.io/zone
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Read the scheduler’s unschedulable reason first. More nodes cannot fix incompatible affinity, taints, quota, storage topology, or a node group maximum.

## References

- [Cluster Autoscaler project and provider documentation](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler)
- [Kubernetes scheduling](https://kubernetes.io/docs/concepts/scheduling-eviction/)
