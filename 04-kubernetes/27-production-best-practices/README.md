# Production Best Practices

Combine availability, safe changes, security, capacity, observability, and recovery into an operational workload design.

## Mental model

A reliable service needs enough replicas across meaningful failure domains, well-defined health, bounded resource use, safe rollout behavior, and tested recovery. Kubernetes objects alone do not guarantee application availability.

The fields to recognize are `probes; topologySpreadConstraints; PDB; rollout strategy; resource requests; RBAC`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl rollout status deployment/NAME -n NAMESPACE; kubectl get pdb -A; kubectl get events -A
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A PodDisruptionBudget covers some voluntary disruptions, not node failures or application correctness. Replicas on one failure domain still share risk.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

A reliable service needs enough replicas across meaningful failure domains, well-defined health, bounded resource use, safe rollout behavior, and tested recovery. Kubernetes objects alone do not guarantee application availability.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Production Best Practices](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
