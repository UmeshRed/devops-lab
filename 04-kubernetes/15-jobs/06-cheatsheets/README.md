# Jobs: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `completions` |
| What drives or selects it? | ` parallelism` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A Job with repeated failures may have a bad command, missing input, insufficient permissions, or a resource problem. Inspect Pod logs and Job events. |

## Commands

```sh
kubectl get jobs,pods -n NAMESPACE; kubectl describe job NAME -n NAMESPACE; kubectl logs job/NAME -n NAMESPACE
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
