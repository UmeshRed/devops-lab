# Service Mesh: References

A service mesh manages service-to-service communication features such as identity, encryption, traffic policy, and telemetry. Understand the data plane, control plane, failure modes, and operational cost before adoption.

## What to learn here

Use official Kubernetes or project documentation for API behavior and version-specific fields. Record the relevant concepts and verify examples against the cluster version in use.

## Practice and verification

```sh
kubectl get pods -A; kubectl get events -A; inspect mesh control-plane and proxy health
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A mesh adds dependencies to every request path. Keep application timeouts and retries bounded and avoid retry amplification during outages.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
