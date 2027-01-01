# Services: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl get svc,endpointslices -A; kubectl describe svc SERVICE; kubectl port-forward service/SERVICE 8080:80
```

## Topic-specific failure

If the Service exists but has no ready endpoints, check labels, namespace, Pod readiness, and named or numeric targetPort values.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
