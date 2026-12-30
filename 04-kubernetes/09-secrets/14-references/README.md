# Secrets: References

Secrets carry sensitive values to workloads. Base64 encoding in a manifest is not encryption; restrict RBAC, enable encryption at rest, avoid committing real values, and prefer an external secret provider when available.

## What to learn here

Use official Kubernetes or project documentation for API behavior and version-specific fields. Record the relevant concepts and verify examples against the cluster version in use.

## Practice and verification

```sh
kubectl describe secret NAME; kubectl get secret NAME -o jsonpath={.type}; kubectl auth can-i get secrets -n NAMESPACE
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Do not print Secret data into terminal logs or shell history. A workload should receive only the specific keys it needs.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
