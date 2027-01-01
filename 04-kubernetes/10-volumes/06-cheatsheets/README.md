# Volumes: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `spec.volumes` |
| What drives or selects it? | ` volumeMounts` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A mount failure appears in Pod events; a permission failure may be caused by container UID, fsGroup, or storage-driver behavior. |

## Commands

```sh
kubectl describe pod POD; kubectl exec POD -c CONTAINER -- df -h; kubectl get pvc -n NAMESPACE
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
