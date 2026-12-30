# ReplicaSets: Troubleshooting

A ReplicaSet maintains a desired number of matching Pods. In normal application delivery, a Deployment owns ReplicaSets and creates new ones for revisions; learn the controller directly to understand reconciliation and ownership.

## What to learn here

Follow evidence from the resource status to events and dependent resources. Form one hypothesis, test it with a read-only command, then make the smallest reversible correction.

## Practice and verification

```sh
kubectl get rs; kubectl describe rs NAME; kubectl scale rs NAME --replicas=3
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Do not edit a Deployment-managed ReplicaSet to make a lasting change. The parent Deployment can reconcile it back to its Pod template.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
