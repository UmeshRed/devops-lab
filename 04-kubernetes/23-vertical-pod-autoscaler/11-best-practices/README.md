# Vertical Pod Autoscaler: best practices

- **Make the lifecycle explicit.** VPA needs its recommender and admission/update components installed. Modes determine whether it only recommends or changes requests, sometimes by recreating Pods. Compatibility with HPA and workload disruption must be evaluated.
- **Use the fields intentionally.** Review `targetRef; updatePolicy.updateMode; resourcePolicy; status.recommendation` and document non-default choices.
- **Make failure visible.** A missing VPA CRD or controller means no recommendation is produced. Check installation and conditions before changing workload requests.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
