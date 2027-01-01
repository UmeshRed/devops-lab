# Persistent Volumes: theory

Request durable storage through PVCs and understand the PV binding and reclamation lifecycle.

## Controller and resource model

A PVC is a namespaced request; a PV represents storage. Binding is one-to-one and considers capacity, access mode, volume mode, and storage class. Deleting a claim can trigger different reclaim behavior depending on the PV and provisioner.

The important API fields are `PersistentVolume; PersistentVolumeClaim; accessModes; resources.requests.storage; storageClassName; reclaimPolicy`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
