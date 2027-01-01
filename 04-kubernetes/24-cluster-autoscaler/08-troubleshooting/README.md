# Cluster Autoscaler: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl get nodes; kubectl describe pod POD; kubectl get events -A --sort-by=.metadata.creationTimestamp
```

## Topic-specific failure

Adding nodes cannot fix a selector, taint, quota, topology, or storage constraint that the new nodes also fail. Read the scheduler’s exact reason first.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
