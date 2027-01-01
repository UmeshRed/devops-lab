# Observability: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `conditions` |
| What drives or selects it? | ` events` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | High-cardinality metric labels can overwhelm a metrics system. A liveness probe that fails during a dependency outage can trigger a restart storm. |

## Commands

```sh
kubectl describe pod POD; kubectl logs POD -c CONTAINER --since=10m; kubectl top pods -A
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
