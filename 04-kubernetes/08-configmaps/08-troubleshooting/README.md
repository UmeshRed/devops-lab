# ConfigMaps: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl get configmap -n NAMESPACE; kubectl describe configmap NAME; kubectl rollout restart deployment/NAME
```

## Topic-specific failure

A key mismatch can leave an environment variable unset or a file absent. Updating a ConfigMap does not automatically restart containers that consume environment variables.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
