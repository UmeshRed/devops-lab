# Volumes: best practices

- **Make the lifecycle explicit.** The Pod declares a volume source, then each container selects a mount path. emptyDir survives container restarts but is removed when the Pod is removed from its node; a PVC requests storage with a separate lifecycle.
- **Use the fields intentionally.** Review `spec.volumes; volumeMounts; emptyDir; persistentVolumeClaim` and document non-default choices.
- **Make failure visible.** A mount failure appears in Pod events; a permission failure may be caused by container UID, fsGroup, or storage-driver behavior.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
