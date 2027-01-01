# Jobs: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl get jobs,pods -n NAMESPACE; kubectl describe job NAME -n NAMESPACE; kubectl logs job/NAME -n NAMESPACE
```

## Topic-specific failure

A Job with repeated failures may have a bad command, missing input, insufficient permissions, or a resource problem. Inspect Pod logs and Job events.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
