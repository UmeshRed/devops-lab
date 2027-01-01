# RBAC: best practices

- **Make the lifecycle explicit.** A Role grants verbs on resources inside one namespace. A ClusterRole can describe cluster-scoped or reusable permissions. Bindings attach those permissions to subjects; a ClusterRoleBinding is cluster-wide.
- **Use the fields intentionally.** Review `rules.apiGroups; resources; verbs; RoleBinding.subjects; roleRef` and document non-default choices.
- **Make failure visible.** Granting list or watch on Secrets exposes their contents. Broad wildcards and ClusterRoleBindings often exceed the workload’s needs.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
