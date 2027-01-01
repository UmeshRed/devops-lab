# Persistent Volumes: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl get pv,pvc -A; kubectl describe pvc CLAIM -n NAMESPACE; kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp
```

## Topic-specific failure

A Pending claim may have no compatible PV or provisioner, or may wait for a consuming Pod due to volume binding mode. Inspect events and the StorageClass.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
