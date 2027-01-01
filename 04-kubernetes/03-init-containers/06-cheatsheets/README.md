# Init containers: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `spec.initContainers` |
| What drives or selects it? | ` command` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A Pod stuck at Init often has a failing command, image pull error, or volume permission problem. Check init-container events and logs before restarting the Pod. |

## Commands

```sh
kubectl get pod POD -w; kubectl describe pod POD; kubectl logs POD -c INIT --previous
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
