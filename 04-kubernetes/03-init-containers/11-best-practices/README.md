# Init containers: best practices

- **Make the lifecycle explicit.** Init containers run sequentially before application containers. A failed init container is retried according to Pod restart behavior; the application does not start until every init container succeeds.
- **Use the fields intentionally.** Review `spec.initContainers; command; volumeMounts; restartPolicy` and document non-default choices.
- **Make failure visible.** A Pod stuck at Init often has a failing command, image pull error, or volume permission problem. Check init-container events and logs before restarting the Pod.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
