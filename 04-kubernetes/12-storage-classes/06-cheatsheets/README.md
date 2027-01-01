# Storage Classes: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `provisioner` |
| What drives or selects it? | ` parameters` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A default StorageClass can provision unexpected storage. A PVC may remain Pending when the provisioner is absent, parameters are invalid, or topology cannot satisfy the workload. |

## Commands

```sh
kubectl get storageclass; kubectl describe storageclass CLASS; kubectl get pvc -A
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
