# cert-manager: Production operations

cert-manager automates certificate lifecycle through Issuer or ClusterIssuer resources and Certificate requests. Issuance depends on an issuer-specific challenge, identity, and reachable validation path.

## What to learn here

Define rollout, monitoring, rollback, capacity, backup or recovery, and access responsibilities. Practice the runbook in a safe environment and record assumptions.

## Practice and verification

```sh
kubectl get issuer,clusterissuer,certificate -A; kubectl describe certificate NAME; kubectl get challenges,orders -A
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Certificate readiness is a chain of resources. Inspect events on the Certificate, request, Order, and Challenge, and protect issuer credentials.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
