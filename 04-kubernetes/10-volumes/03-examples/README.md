# Volumes: examples

## Example: A mount failure appears in Pod events; a permission failure may be caused by container UID, fsGroup, or storage-driver behavior.

The Pod declares a volume source, then each container selects a mount path. emptyDir survives container restarts but is removed when the Pod is removed from its node; a PVC requests storage with a separate lifecycle.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `spec.volumes; volumeMounts; emptyDir; persistentVolumeClaim`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `spec.volumes`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
