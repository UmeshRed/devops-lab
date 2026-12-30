# Istio: References

Istio adds service networking features through control-plane configuration and data-plane proxies or ambient components. Traffic policy, identity, telemetry, and gateways must match the installed Istio mode and version.

## What to learn here

Use official Kubernetes or project documentation for API behavior and version-specific fields. Record the relevant concepts and verify examples against the cluster version in use.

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
