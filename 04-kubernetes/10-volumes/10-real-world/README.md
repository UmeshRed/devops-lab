# Volumes: real-world use

## Scenario

A mount failure appears in Pod events; a permission failure may be caused by container UID, fsGroup, or storage-driver behavior.

## Operational design

The Pod declares a volume source, then each container selects a mount path. emptyDir survives container restarts but is removed when the Pod is removed from its node; a PVC requests storage with a separate lifecycle.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
