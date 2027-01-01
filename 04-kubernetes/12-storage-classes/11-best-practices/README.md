# Storage Classes: best practices

- **Make the lifecycle explicit.** A StorageClass names a CSI or other provisioner and may define parameters, reclaim policy, and binding timing. Those values are driver-specific; Kubernetes does not provide one universal storage backend.
- **Use the fields intentionally.** Review `provisioner; parameters; reclaimPolicy; volumeBindingMode; allowVolumeExpansion` and document non-default choices.
- **Make failure visible.** A default StorageClass can provision unexpected storage. A PVC may remain Pending when the provisioner is absent, parameters are invalid, or topology cannot satisfy the workload.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
