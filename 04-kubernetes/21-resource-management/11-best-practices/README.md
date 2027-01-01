# Resource Management: best practices

- **Make the lifecycle explicit.** The scheduler places Pods using requests. CPU limits can throttle; memory above a limit can lead to an OOM kill. Namespace quotas and limit ranges constrain aggregate or per-object declarations.
- **Use the fields intentionally.** Review `resources.requests; resources.limits; ResourceQuota; LimitRange; QoS class` and document non-default choices.
- **Make failure visible.** A Pod can be Pending when requests do not fit; a container can restart after OOM; CPU throttling may increase latency. Use events and metrics to distinguish them.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
