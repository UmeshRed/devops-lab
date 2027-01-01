# CKA Labs: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl config current-context; kubectl get nodes; kubectl explain RESOURCE.spec; kubectl get events -A
```

## Topic-specific failure

A correct command sent to the wrong context or namespace can still change the wrong cluster. Verify context and scope before every mutation.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
