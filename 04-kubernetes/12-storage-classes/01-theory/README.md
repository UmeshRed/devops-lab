# Storage Classes: theory

Describe dynamic volume provisioning and the policy chosen by a PVC.

## Controller and resource model

A StorageClass names a CSI or other provisioner and may define parameters, reclaim policy, and binding timing. Those values are driver-specific; Kubernetes does not provide one universal storage backend.

The important API fields are `provisioner; parameters; reclaimPolicy; volumeBindingMode; allowVolumeExpansion`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
