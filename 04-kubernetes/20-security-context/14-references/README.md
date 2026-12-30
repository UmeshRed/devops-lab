# Security Context: References

Security contexts configure user and group identity, Linux capabilities, privilege escalation, seccomp, and filesystem behavior for a Pod or container. Align settings with the image and mounted storage.

## What to learn here

Use official Kubernetes or project documentation for API behavior and version-specific fields. Record the relevant concepts and verify examples against the cluster version in use.

## Practice and verification

```sh
kubectl get pod POD -o yaml; kubectl describe pod POD; kubectl exec POD -- id
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A stricter context can expose image assumptions such as writing to a root-owned directory. Fix image ownership and writable paths instead of granting broad privilege.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
