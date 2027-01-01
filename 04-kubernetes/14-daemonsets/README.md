# DaemonSets

Run a Pod on each eligible node for node-level agents.

## Mental model

The DaemonSet controller creates a Pod for every node matching its placement rules. Node selectors, affinity, and tolerations affect eligibility; DaemonSets often need elevated access, so review their privileges closely.

The fields to recognize are `spec.template; nodeSelector; affinity; tolerations; updateStrategy`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl get daemonset -A; kubectl get pods -o wide -l app=agent; kubectl describe daemonset NAME -n NAMESPACE
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A missing Pod on a node may be caused by selectors, taints, resource pressure, or admission policy. Compare eligible nodes with actual DaemonSet Pods.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

The DaemonSet controller creates a Pod for every node matching its placement rules. Node selectors, affinity, and tolerations affect eligibility; DaemonSets often need elevated access, so review their privileges closely.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [DaemonSets](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
