# StatefulSets: References

StatefulSets manage Pods that need stable identities, ordered lifecycle behavior, and often one persistent claim per replica. They are useful for clustered systems whose members cannot be treated as interchangeable.

## What to learn here

Use official Kubernetes or project documentation for API behavior and version-specific fields. Record the relevant concepts and verify examples against the cluster version in use.

## Practice and verification

```sh
kubectl get statefulset,pods,pvc; kubectl describe statefulset NAME; kubectl rollout status statefulset/NAME
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

StatefulSet ordinals and persistent claims preserve identity, not application consistency. Follow the database or cluster software’s own replication and recovery procedures.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
