# Production Best Practices: best practices

- **Make the lifecycle explicit.** A reliable service needs enough replicas across meaningful failure domains, well-defined health, bounded resource use, safe rollout behavior, and tested recovery. Kubernetes objects alone do not guarantee application availability.
- **Use the fields intentionally.** Review `probes; topologySpreadConstraints; PDB; rollout strategy; resource requests; RBAC` and document non-default choices.
- **Make failure visible.** A PodDisruptionBudget covers some voluntary disruptions, not node failures or application correctness. Replicas on one failure domain still share risk.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
