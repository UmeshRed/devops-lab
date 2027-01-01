# Volumes: theory

Share files among containers and connect a Pod to temporary or persistent storage.

## Controller and resource model

The Pod declares a volume source, then each container selects a mount path. emptyDir survives container restarts but is removed when the Pod is removed from its node; a PVC requests storage with a separate lifecycle.

The important API fields are `spec.volumes; volumeMounts; emptyDir; persistentVolumeClaim`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
