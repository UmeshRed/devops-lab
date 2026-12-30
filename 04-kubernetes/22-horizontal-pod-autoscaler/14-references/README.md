# Horizontal Pod Autoscaler: References

The HorizontalPodAutoscaler adjusts workload replica counts from metrics. It needs a scalable target and a metrics API; resource utilization calculations also depend on container requests.

## What to learn here

Use official Kubernetes or project documentation for API behavior and version-specific fields. Record the relevant concepts and verify examples against the cluster version in use.

## Practice and verification

```sh
kubectl get hpa -A; kubectl describe hpa NAME; kubectl top pods -n NAMESPACE
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Missing metrics or resource requests can leave an HPA unable to calculate desired replicas. Check its conditions and events before changing thresholds.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
