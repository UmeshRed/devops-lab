# StatefulSets: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `spec.serviceName` |
| What drives or selects it? | ` spec.replicas` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A Pod may remain Pending because its per-replica claim cannot provision or bind. Ordered rollout can wait on a Pod that never becomes Ready. |

## Commands

```sh
kubectl get statefulset,pods,pvc -n NAMESPACE; kubectl describe statefulset NAME; kubectl rollout status statefulset/NAME
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
