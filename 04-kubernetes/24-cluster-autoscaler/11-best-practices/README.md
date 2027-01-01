# Cluster Autoscaler: best practices

- **Make the lifecycle explicit.** Cluster Autoscaler integrates with a supported cloud or infrastructure node group. It responds to unschedulable Pods and scale-down candidates, subject to constraints such as PDBs, local storage, affinity, and provider limits.
- **Use the fields intentionally.** Review `node group min/max; scale-up; scale-down; expander; Pod scheduling constraints` and document non-default choices.
- **Make failure visible.** Adding nodes cannot fix a selector, taint, quota, topology, or storage constraint that the new nodes also fail. Read the scheduler’s exact reason first.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
