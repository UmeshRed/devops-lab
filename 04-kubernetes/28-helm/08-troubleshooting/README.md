# Helm: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
helm lint ./chart; helm template RELEASE ./chart -f values.yaml; helm history RELEASE -n NAMESPACE
```

## Topic-specific failure

A successful render does not prove the cluster accepts every resource. Check CRDs, immutable fields, hooks, permissions, and the chart’s supported Kubernetes range.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
