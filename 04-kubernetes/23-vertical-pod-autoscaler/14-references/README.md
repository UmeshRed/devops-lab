# Vertical Pod Autoscaler: References

Vertical Pod Autoscaler components recommend or apply resource request changes. Modes determine whether recommendations only appear or Pods can be updated or recreated; disruption and controller interaction matter.

## What to learn here

Use official Kubernetes or project documentation for API behavior and version-specific fields. Record the relevant concepts and verify examples against the cluster version in use.

## Practice and verification

```sh
kubectl get vpa -A; kubectl describe vpa NAME; kubectl get pods -n NAMESPACE
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Verify the VPA installation and update mode before use. Avoid having horizontal and vertical policies fight over the same resource signal.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
