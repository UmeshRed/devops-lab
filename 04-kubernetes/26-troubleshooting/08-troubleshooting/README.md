# Troubleshooting: Troubleshooting

Troubleshoot from the user-visible symptom toward the responsible layer: request path, Service endpoints, Pod readiness, container state, scheduling, and dependencies. Capture evidence before changing the system.

## What to learn here

Follow evidence from the resource status to events and dependent resources. Form one hypothesis, test it with a read-only command, then make the smallest reversible correction.

## Practice and verification

```sh
kubectl get events -A --sort-by=.lastTimestamp; kubectl describe pod POD; kubectl logs POD -c CONTAINER --previous
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

A restart count is a clue, not a diagnosis. Check previous-container logs, events, probes, resource pressure, and recent changes together.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
