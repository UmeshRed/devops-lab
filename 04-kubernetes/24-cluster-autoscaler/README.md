# Cluster Autoscaler

Adjust node-group capacity when Pods cannot schedule or nodes are safely underused.

## Mental model

Cluster Autoscaler integrates with a supported cloud or infrastructure node group. It responds to unschedulable Pods and scale-down candidates, subject to constraints such as PDBs, local storage, affinity, and provider limits.

Cluster Autoscaler watches unschedulable Pods and provider-managed node groups. Node-group bounds and discovery settings are installation-specific; inspect the provider integration and autoscaler logs alongside Kubernetes scheduler events.

## First checks

```sh
kubectl get nodes; kubectl describe pod POD; kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

Adding nodes cannot fix a selector, taint, quota, topology, or storage constraint that the new nodes also fail. Read the scheduler’s exact reason first.

## Practice exercise

Use the [read-only lab](02-labs/README.md) to classify one unschedulable Pod. Only run a scale-up exercise in an isolated provider sandbox with explicit capacity and cost limits.

## Operational boundary

Cluster Autoscaler integrates with a supported cloud or infrastructure node group. It responds to unschedulable Pods and scale-down candidates, subject to constraints such as PDBs, local storage, affinity, and provider limits.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Cluster Autoscaler](14-references/README.md)
