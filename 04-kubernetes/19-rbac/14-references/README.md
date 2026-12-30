# RBAC: References

Role-based access control grants permissions through Roles or ClusterRoles bound to users, groups, or service accounts. Begin with the narrowest resource and verbs needed by a workload.

## What to learn here

Use official Kubernetes or project documentation for API behavior and version-specific fields. Record the relevant concepts and verify examples against the cluster version in use.

## Practice and verification

```sh
kubectl auth can-i VERB RESOURCE --as=USER -n NAMESPACE; kubectl get role,rolebinding -A; kubectl describe rolebinding NAME
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A namespace RoleBinding can bind a ClusterRole while limiting its grant to that namespace. Avoid broad cluster-admin grants for application identities.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
