# Storage Classes: examples

## Example: A default StorageClass can provision unexpected storage. A PVC may remain Pending when the provisioner is absent, parameters are invalid, or topology cannot satisfy the workload.

A StorageClass names a CSI or other provisioner and may define parameters, reclaim policy, and binding timing. Those values are driver-specific; Kubernetes does not provide one universal storage backend.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `provisioner; parameters; reclaimPolicy; volumeBindingMode; allowVolumeExpansion`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `provisioner`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
