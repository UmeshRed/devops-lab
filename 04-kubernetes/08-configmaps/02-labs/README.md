# ConfigMaps: Labs

ConfigMaps hold non-confidential configuration as key-value data. Consume values as environment variables or mounted files, and roll workloads when applications must reload changed values.

## What to learn here

Use a disposable namespace and record the starting state. Apply one small change, observe status and events, then clean up only the resources created by the exercise.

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
