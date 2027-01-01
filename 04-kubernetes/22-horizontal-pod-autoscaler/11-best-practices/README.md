# Horizontal Pod Autoscaler: best practices

- **Make the lifecycle explicit.** The HPA controller periodically calculates desired replicas from observed metrics and target values. Resource utilization depends on resource requests; custom metrics require a compatible metrics pipeline.
- **Use the fields intentionally.** Review `scaleTargetRef; minReplicas; maxReplicas; metrics; behavior` and document non-default choices.
- **Make failure visible.** Unknown metrics or missing requests can prevent a replica recommendation. If HPA owns replicas, avoid manually setting the workload’s replica field.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
