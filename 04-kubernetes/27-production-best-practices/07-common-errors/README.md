# Production Best Practices: Common errors

Production readiness spans rollout safety, capacity, access control, recovery, observability, and ownership. Define what healthy service means and rehearse rollback and restore paths before incidents.

## What to learn here

For each symptom, connect the visible message to a likely cause and a confirming command. Avoid changing several variables at once because that hides the cause.

## Practice and verification

```sh
kubectl rollout status deployment/NAME; kubectl get pdb -A; kubectl get events -A
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A PodDisruptionBudget limits some voluntary disruptions; it does not guarantee availability during failures or replace capacity planning.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
