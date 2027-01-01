# Persistent Volumes: real-world use

## Scenario

A Pending claim may have no compatible PV or provisioner, or may wait for a consuming Pod due to volume binding mode. Inspect events and the StorageClass.

## Operational design

A PVC is a namespaced request; a PV represents storage. Binding is one-to-one and considers capacity, access mode, volume mode, and storage class. Deleting a claim can trigger different reclaim behavior depending on the PV and provisioner.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
