# CKA Labs: Theory

CKA-style practice builds speed with core Kubernetes administration tasks: context selection, resource inspection, manifests, networking, storage, scheduling, and troubleshooting. Use disposable clusters and verify every result.

## What to learn here

Explain the object model and reconciliation loop. Identify which controller owns the resource, what desired state it stores, and which status fields show progress or failure.

## Practice and verification

```sh
kubectl config current-context; kubectl get nodes; kubectl explain RESOURCE.spec; kubectl get events -A
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Always confirm the active context and namespace before a change. Practice recovery steps in a disposable environment, not a shared cluster.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
