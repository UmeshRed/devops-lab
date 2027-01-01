# Secrets: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl describe secret NAME -n NAMESPACE; kubectl auth can-i get secrets -n NAMESPACE; kubectl get events -n NAMESPACE
```

## Topic-specific failure

A Secret manifest in Git is readable by repository users even when its data is base64. Do not print decoded values; restrict mounts and RBAC.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
