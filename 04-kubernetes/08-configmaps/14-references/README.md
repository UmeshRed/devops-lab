# ConfigMaps: References

ConfigMaps hold non-confidential configuration as key-value data. Consume values as environment variables or mounted files, and roll workloads when applications must reload changed values.

## What to learn here

Use official Kubernetes or project documentation for API behavior and version-specific fields. Record the relevant concepts and verify examples against the cluster version in use.

## Practice and verification

```sh
kubectl create configmap app-settings --from-literal=LOG_LEVEL=info; kubectl describe configmap app-settings
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Mounted ConfigMap files update eventually, but environment variables do not change in an already-running process. Plan an explicit rollout or reload mechanism.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
