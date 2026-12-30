# Kustomize: Troubleshooting

Kustomize composes Kubernetes YAML through bases, overlays, patches, generators, and transformations without a template language. Use overlays to express environment differences explicitly.

## What to learn here

Follow evidence from the resource status to events and dependent resources. Form one hypothesis, test it with a read-only command, then make the smallest reversible correction.

## Practice and verification

```sh
kubectl kustomize ./overlays/dev; kubectl diff -k ./overlays/prod; kubectl apply -k ./overlays/dev
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Review the fully rendered output. Overlays can accidentally replace lists or selectors in ways that change workload behavior.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
