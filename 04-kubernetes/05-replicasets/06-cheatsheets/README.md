# ReplicaSets: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `spec.replicas` |
| What drives or selects it? | ` spec.selector` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | Manually changing a Deployment-owned ReplicaSet is temporary because the Deployment may reconcile from its Pod template. Change the Deployment instead. |

## Commands

```sh
kubectl get rs; kubectl describe rs NAME; kubectl get pods -l app=web -o wide
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
