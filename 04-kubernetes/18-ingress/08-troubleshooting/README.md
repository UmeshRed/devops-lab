# Ingress: Troubleshooting

Ingress defines HTTP and HTTPS routing rules, but needs an Ingress controller to implement them. Hostnames, paths, TLS configuration, and controller-specific annotations determine the external request path.

## What to learn here

Follow evidence from the resource status to events and dependent resources. Form one hypothesis, test it with a read-only command, then make the smallest reversible correction.

## Practice and verification

```sh
kubectl get ingress -A; kubectl describe ingress NAME; kubectl get ingressclass
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Ingress is an API contract, not a load balancer by itself. Confirm the controller, DNS, certificate, and backend Service are all configured.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
