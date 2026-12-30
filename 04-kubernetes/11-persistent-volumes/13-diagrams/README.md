# Persistent Volumes: Diagrams

PersistentVolumes represent provisioned storage resources; PersistentVolumeClaims request storage for workloads. The binding process matches capacity, access modes, volume mode, and storage class.

## What to learn here

Draw the resource relationships and request or reconciliation path. Label ownership, selectors, namespaces, and external dependencies; diagrams should help diagnose a broken link.

## Practice and verification

```sh
kubectl get pv,pvc -A; kubectl describe pvc CLAIM; kubectl get events --sort-by=.lastTimestamp
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A Pending claim is a scheduling and provisioning signal. Inspect its events and storage class before changing application Pods.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
