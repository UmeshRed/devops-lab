# Observability: Troubleshooting

Observability combines metrics, logs, and traces with useful labels and service context. Kubernetes health probes affect traffic and restarts; they are not substitutes for application telemetry or alerts.

## What to learn here

Follow evidence from the resource status to events and dependent resources. Form one hypothesis, test it with a read-only command, then make the smallest reversible correction.

## Practice and verification

```sh
kubectl get pods -A; kubectl logs POD -c CONTAINER --since=10m; kubectl describe pod POD
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Keep high-cardinality identifiers out of metric labels. Correlate a symptom with workload revision, node events, and application telemetry.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
