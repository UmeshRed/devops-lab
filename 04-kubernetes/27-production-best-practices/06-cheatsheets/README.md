# Production Best Practices: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `probes` |
| What drives or selects it? | ` topologySpreadConstraints` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A PodDisruptionBudget covers some voluntary disruptions, not node failures or application correctness. Replicas on one failure domain still share risk. |

## Commands

```sh
kubectl rollout status deployment/NAME -n NAMESPACE; kubectl get pdb -A; kubectl get events -A
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
