# Resource Management: Troubleshooting

Requests guide scheduling and contribute to resource guarantees; limits constrain consumption for supported resources. Set CPU and memory based on observed behavior, then inspect throttling, OOM kills, and placement.

## What to learn here

Follow evidence from the resource status to events and dependent resources. Form one hypothesis, test it with a read-only command, then make the smallest reversible correction.

## Practice and verification

```sh
kubectl top pods -A; kubectl describe pod POD; kubectl get resourcequota,limitrange -A
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Memory above a container limit can trigger an OOM kill. CPU limits can throttle work; requests that are too high can leave capacity unusable.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
