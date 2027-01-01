# Storage Classes: interview questions

## What problem does this resource solve?

Describe dynamic volume provisioning and the policy chosen by a PVC.

## How does Kubernetes implement the desired state?

A StorageClass names a CSI or other provisioner and may define parameters, reclaim policy, and binding timing. Those values are driver-specific; Kubernetes does not provide one universal storage backend.

## Which fields and commands would you inspect first?

Start with `provisioner; parameters; reclaimPolicy; volumeBindingMode; allowVolumeExpansion` and use: ` kubectl get storageclass; kubectl describe storageclass CLASS; kubectl get pvc -A `

## What is a common failure mode?

A default StorageClass can provision unexpected storage. A PVC may remain Pending when the provisioner is absent, parameters are invalid, or topology cannot satisfy the workload.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
