# Horizontal Pod Autoscaler: interview questions

## What problem does this resource solve?

Adjust a workload’s replica count using resource or custom metrics.

## How does Kubernetes implement the desired state?

The HPA controller periodically calculates desired replicas from observed metrics and target values. Resource utilization depends on resource requests; custom metrics require a compatible metrics pipeline.

## Which fields and commands would you inspect first?

Start with `scaleTargetRef; minReplicas; maxReplicas; metrics; behavior` and use: ` kubectl get hpa -A; kubectl describe hpa NAME -n NAMESPACE; kubectl top pods -n NAMESPACE `

## What is a common failure mode?

Unknown metrics or missing requests can prevent a replica recommendation. If HPA owns replicas, avoid manually setting the workload’s replica field.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
