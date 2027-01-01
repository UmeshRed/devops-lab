# Volumes: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl describe pod POD; kubectl exec POD -c CONTAINER -- df -h; kubectl get pvc -n NAMESPACE
```

## Topic-specific failure

A mount failure appears in Pod events; a permission failure may be caused by container UID, fsGroup, or storage-driver behavior.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
