# Network Policies: Real-world use

NetworkPolicies express allowed Pod traffic for network plugins that enforce them. Policies are additive, namespace-scoped, and select Pods; verify the cluster CNI supports enforcement before relying on them.

## What to learn here

Describe a realistic workload, the operational constraint, and how this resource addresses it. Include a failure case and the signal an on-call engineer would inspect.

## Practice and verification

```sh
kubectl get networkpolicy -A; kubectl describe networkpolicy NAME; kubectl get pods --show-labels
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A policy object can exist without being enforced by the cluster network plugin. Test both allowed and denied flows from representative Pods.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
