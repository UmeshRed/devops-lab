# StatefulSets: best practices

- **Make the lifecycle explicit.** A StatefulSet assigns stable ordinals and identities. A governing headless Service supplies stable DNS; volumeClaimTemplates create claims for each replica. StatefulSet identity does not provide database replication or consistency.
- **Use the fields intentionally.** Review `spec.serviceName; spec.replicas; spec.volumeClaimTemplates; podManagementPolicy; updateStrategy` and document non-default choices.
- **Make failure visible.** A Pod may remain Pending because its per-replica claim cannot provision or bind. Ordered rollout can wait on a Pod that never becomes Ready.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
