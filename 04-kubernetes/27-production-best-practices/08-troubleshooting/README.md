# Production Best Practices: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl rollout status deployment/NAME -n NAMESPACE; kubectl get pdb -A; kubectl get events -A
```

## Topic-specific failure

A PodDisruptionBudget covers some voluntary disruptions, not node failures or application correctness. Replicas on one failure domain still share risk.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
