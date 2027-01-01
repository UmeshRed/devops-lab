# Persistent Volumes: best practices

- **Make the lifecycle explicit.** A PVC is a namespaced request; a PV represents storage. Binding is one-to-one and considers capacity, access mode, volume mode, and storage class. Deleting a claim can trigger different reclaim behavior depending on the PV and provisioner.
- **Use the fields intentionally.** Review `PersistentVolume; PersistentVolumeClaim; accessModes; resources.requests.storage; storageClassName; reclaimPolicy` and document non-default choices.
- **Make failure visible.** A Pending claim may have no compatible PV or provisioner, or may wait for a consuming Pod due to volume binding mode. Inspect events and the StorageClass.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
