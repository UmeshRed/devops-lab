# CKA Labs: best practices

- **Make the lifecycle explicit.** Strong exam practice depends on accurate context selection, efficient kubectl use, manifests, node operations, networking, storage, and evidence-driven troubleshooting. Confirm current exam objectives from the certifying organization.
- **Use the fields intentionally.** Review `contexts; namespaces; nodes; workloads; Services; storage; RBAC; scheduling` and document non-default choices.
- **Make failure visible.** A correct command sent to the wrong context or namespace can still change the wrong cluster. Verify context and scope before every mutation.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
