# Troubleshooting: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl get events -A --sort-by=.metadata.creationTimestamp; kubectl describe pod POD -n NAMESPACE; kubectl logs POD -c CONTAINER --previous -n NAMESPACE
```

## Topic-specific failure

A restart count is not a diagnosis. Previous logs, termination reason, events, probes, resource pressure, and recent rollout changes establish the cause.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
