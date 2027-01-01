# RBAC

Grant Kubernetes API permissions to users, groups, and service accounts with least privilege.

## Mental model

A Role grants verbs on resources inside one namespace. A ClusterRole can describe cluster-scoped or reusable permissions. Bindings attach those permissions to subjects; a ClusterRoleBinding is cluster-wide.

The fields to recognize are `rules.apiGroups; resources; verbs; RoleBinding.subjects; roleRef`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl auth can-i list pods --as=system:serviceaccount:TEAM:reader -n TEAM; kubectl get roles,rolebindings -n NAMESPACE
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

Granting list or watch on Secrets exposes their contents. Broad wildcards and ClusterRoleBindings often exceed the workload’s needs.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

A Role grants verbs on resources inside one namespace. A ClusterRole can describe cluster-scoped or reusable permissions. Bindings attach those permissions to subjects; a ClusterRoleBinding is cluster-wide.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [RBAC](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
