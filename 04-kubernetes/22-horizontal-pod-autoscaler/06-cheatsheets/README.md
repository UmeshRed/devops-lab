# Horizontal Pod Autoscaler: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `scaleTargetRef` |
| What drives or selects it? | ` minReplicas` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | Unknown metrics or missing requests can prevent a replica recommendation. If HPA owns replicas, avoid manually setting the workload’s replica field. |

## Commands

```sh
kubectl get hpa -A; kubectl describe hpa NAME -n NAMESPACE; kubectl top pods -n NAMESPACE
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
