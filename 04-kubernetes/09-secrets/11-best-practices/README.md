# Secrets: best practices

- **Make the lifecycle explicit.** Secret data is base64-encoded by the API representation; encoding is not confidentiality. Access depends on RBAC, etcd encryption configuration, node and process security, and which containers receive the value.
- **Use the fields intentionally.** Review `type; data; stringData; secretKeyRef; volumes.secret` and document non-default choices.
- **Make failure visible.** A Secret manifest in Git is readable by repository users even when its data is base64. Do not print decoded values; restrict mounts and RBAC.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
