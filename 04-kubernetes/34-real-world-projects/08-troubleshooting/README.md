# Real-world Projects: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl apply -k ./; kubectl rollout status deployment/NAME -n NAMESPACE; kubectl get pods,svc,pvc -n NAMESPACE
```

## Topic-specific failure

Projects often omit ownership, cleanup, network boundaries, and data recovery. Define those before adding optional tools or production-like complexity.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
