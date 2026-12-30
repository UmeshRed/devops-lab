# Helm: Labs

Helm packages Kubernetes resources as charts with values and release history. Keep defaults safe, document values, and inspect rendered manifests before installing or upgrading.

## What to learn here

Use a disposable namespace and record the starting state. Apply one small change, observe status and events, then clean up only the resources created by the exercise.

## Practice and verification

```sh
helm lint ./chart; helm template RELEASE ./chart -f values.yaml; helm history RELEASE -n NAMESPACE
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A rendered manifest is the useful review artifact. Check chart dependencies, hooks, immutable fields, and rollback implications before release.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
