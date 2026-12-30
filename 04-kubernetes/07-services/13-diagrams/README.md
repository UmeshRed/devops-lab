# Services: Diagrams

A Service provides a stable virtual address for a changing set of Pods. Selectors create EndpointSlices from matching, ready Pods; the Service type controls how clients reach that address.

## What to learn here

Draw the resource relationships and request or reconciliation path. Label ownership, selectors, namespaces, and external dependencies; diagrams should help diagnose a broken link.

## Practice and verification

```sh
kubectl get svc,endpointslices; kubectl describe svc SERVICE; kubectl port-forward service/SERVICE 8080:80
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A Service with no endpoints usually has a selector, namespace, readiness, or port mismatch. Confirm EndpointSlices before debugging the network path.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
