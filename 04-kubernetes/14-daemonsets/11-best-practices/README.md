# DaemonSets: best practices

- **Make the lifecycle explicit.** The DaemonSet controller creates a Pod for every node matching its placement rules. Node selectors, affinity, and tolerations affect eligibility; DaemonSets often need elevated access, so review their privileges closely.
- **Use the fields intentionally.** Review `spec.template; nodeSelector; affinity; tolerations; updateStrategy` and document non-default choices.
- **Make failure visible.** A missing Pod on a node may be caused by selectors, taints, resource pressure, or admission policy. Compare eligible nodes with actual DaemonSet Pods.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
