# Troubleshooting: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `conditions` |
| What drives or selects it? | ` events` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A restart count is not a diagnosis. Previous logs, termination reason, events, probes, resource pressure, and recent rollout changes establish the cause. |

## Commands

```sh
kubectl get events -A --sort-by=.metadata.creationTimestamp; kubectl describe pod POD -n NAMESPACE; kubectl logs POD -c CONTAINER --previous -n NAMESPACE
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
