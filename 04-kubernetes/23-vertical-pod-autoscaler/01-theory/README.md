# Vertical Pod Autoscaler: Theory

Vertical Pod Autoscaler components recommend or apply resource request changes. Modes determine whether recommendations only appear or Pods can be updated or recreated; disruption and controller interaction matter.

## What to learn here

Explain the object model and reconciliation loop. Identify which controller owns the resource, what desired state it stores, and which status fields show progress or failure.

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
