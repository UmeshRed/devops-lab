# Security Context: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `runAsNonRoot` |
| What drives or selects it? | ` runAsUser` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A Pod can fail to start when an image requires root or a mounted directory is not writable by its configured UID. Inspect events and correct image or volume ownership. |

## Commands

```sh
kubectl get pod POD -o yaml; kubectl exec POD -c CONTAINER -- id; kubectl describe pod POD
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
