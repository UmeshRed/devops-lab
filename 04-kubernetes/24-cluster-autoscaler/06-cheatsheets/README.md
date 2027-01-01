# Cluster Autoscaler: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `node group min/max` |
| What drives or selects it? | ` scale-up` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | Adding nodes cannot fix a selector, taint, quota, topology, or storage constraint that the new nodes also fail. Read the scheduler’s exact reason first. |

## Commands

```sh
kubectl get nodes; kubectl describe pod POD; kubectl get events -A --sort-by=.metadata.creationTimestamp
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
