# Istio: Diagrams

Istio adds service networking features through control-plane configuration and data-plane proxies or ambient components. Traffic policy, identity, telemetry, and gateways must match the installed Istio mode and version.

## What to learn here

Draw the resource relationships and request or reconciliation path. Label ownership, selectors, namespaces, and external dependencies; diagrams should help diagnose a broken link.

## Practice and verification

```sh
istioctl analyze -A; istioctl proxy-status; kubectl get gateways,virtualservices -A
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Istio APIs and behavior vary by release and deployment mode. Check the installed version and analyze configuration before applying examples.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
