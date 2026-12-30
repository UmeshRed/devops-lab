# Labels and selectors: Troubleshooting

Use labels to classify Kubernetes objects and selectors to find the intended set. Services and controllers depend on selectors matching the right Pods, so label conventions are part of application correctness.

## What to learn here

Follow evidence from the resource status to events and dependent resources. Form one hypothesis, test it with a read-only command, then make the smallest reversible correction.

## Practice and verification

```sh
kubectl get pods --show-labels; kubectl get pods -l app=api,track=stable; kubectl describe service SERVICE
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A selector that is too broad can route traffic to the wrong workload; a selector that is too narrow can leave a Service with no endpoints.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
