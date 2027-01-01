# Persistent Volumes: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `PersistentVolume` |
| What drives or selects it? | ` PersistentVolumeClaim` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A Pending claim may have no compatible PV or provisioner, or may wait for a consuming Pod due to volume binding mode. Inspect events and the StorageClass. |

## Commands

```sh
kubectl get pv,pvc -A; kubectl describe pvc CLAIM -n NAMESPACE; kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
