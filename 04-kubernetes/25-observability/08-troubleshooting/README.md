# Observability: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl describe pod POD; kubectl logs POD -c CONTAINER --since=10m; kubectl top pods -A
```

## Topic-specific failure

High-cardinality metric labels can overwhelm a metrics system. A liveness probe that fails during a dependency outage can trigger a restart storm.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
