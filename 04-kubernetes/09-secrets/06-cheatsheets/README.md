# Secrets: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `type` |
| What drives or selects it? | ` data` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A Secret manifest in Git is readable by repository users even when its data is base64. Do not print decoded values; restrict mounts and RBAC. |

## Commands

```sh
kubectl describe secret NAME -n NAMESPACE; kubectl auth can-i get secrets -n NAMESPACE; kubectl get events -n NAMESPACE
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
