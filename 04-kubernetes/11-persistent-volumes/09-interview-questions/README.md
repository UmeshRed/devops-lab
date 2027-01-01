# Persistent Volumes: interview questions

## What problem does this resource solve?

Request durable storage through PVCs and understand the PV binding and reclamation lifecycle.

## How does Kubernetes implement the desired state?

A PVC is a namespaced request; a PV represents storage. Binding is one-to-one and considers capacity, access mode, volume mode, and storage class. Deleting a claim can trigger different reclaim behavior depending on the PV and provisioner.

## Which fields and commands would you inspect first?

Start with `PersistentVolume; PersistentVolumeClaim; accessModes; resources.requests.storage; storageClassName; reclaimPolicy` and use: ` kubectl get pv,pvc -A; kubectl describe pvc CLAIM -n NAMESPACE; kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp `

## What is a common failure mode?

A Pending claim may have no compatible PV or provisioner, or may wait for a consuming Pod due to volume binding mode. Inspect events and the StorageClass.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
