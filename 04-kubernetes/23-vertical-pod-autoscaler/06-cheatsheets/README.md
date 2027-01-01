# Vertical Pod Autoscaler: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `targetRef` |
| What drives or selects it? | ` updatePolicy.updateMode` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A missing VPA CRD or controller means no recommendation is produced. Check installation and conditions before changing workload requests. |

## Commands

```sh
kubectl get vpa -A; kubectl describe vpa NAME -n NAMESPACE; kubectl get pods -n NAMESPACE
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
