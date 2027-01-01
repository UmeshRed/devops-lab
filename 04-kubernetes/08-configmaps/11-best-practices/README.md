# ConfigMaps: best practices

- **Make the lifecycle explicit.** A Pod can read ConfigMap values through environment variables or a volume. Environment values are fixed when the container starts; mounted files can update eventually, but the application must reload them.
- **Use the fields intentionally.** Review `data; binaryData; envFrom; configMapKeyRef; volumes.configMap` and document non-default choices.
- **Make failure visible.** A key mismatch can leave an environment variable unset or a file absent. Updating a ConfigMap does not automatically restart containers that consume environment variables.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
