# RBAC: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `rules.apiGroups` |
| What drives or selects it? | ` resources` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | Granting list or watch on Secrets exposes their contents. Broad wildcards and ClusterRoleBindings often exceed the workload’s needs. |

## Commands

```sh
kubectl auth can-i list pods --as=system:serviceaccount:TEAM:reader -n TEAM; kubectl get roles,rolebindings -n NAMESPACE
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
