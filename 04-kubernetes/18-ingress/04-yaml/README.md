# Ingress: YAML

Ingress defines HTTP and HTTPS routing rules, but needs an Ingress controller to implement them. Hostnames, paths, TLS configuration, and controller-specific annotations determine the external request path.

## What to learn here

Start from the smallest valid manifest and annotate the fields that control behavior. Render or validate the manifest, apply it, then compare the submitted spec with live status.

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
