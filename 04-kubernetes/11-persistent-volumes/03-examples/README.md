# Persistent Volumes: examples

## Example: A Pending claim may have no compatible PV or provisioner, or may wait for a consuming Pod due to volume binding mode. Inspect events and the StorageClass.

A PVC is a namespaced request; a PV represents storage. Binding is one-to-one and considers capacity, access mode, volume mode, and storage class. Deleting a claim can trigger different reclaim behavior depending on the PV and provisioner.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `PersistentVolume; PersistentVolumeClaim; accessModes; resources.requests.storage; storageClassName; reclaimPolicy`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `PersistentVolume`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
