# Security Context: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl get pod POD -o yaml; kubectl exec POD -c CONTAINER -- id; kubectl describe pod POD
```

## Topic-specific failure

A Pod can fail to start when an image requires root or a mounted directory is not writable by its configured UID. Inspect events and correct image or volume ownership.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
