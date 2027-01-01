# Persistent Volumes

Request durable storage through PVCs and understand the PV binding and reclamation lifecycle.

## Mental model

A PVC is a namespaced request; a PV represents storage. Binding is one-to-one and considers capacity, access mode, volume mode, and storage class. `ReadWriteOnce` means one node and can still allow multiple Pods on that node; `ReadWriteOncePod` is the single-Pod mode for supported CSI drivers. Deleting a claim can trigger different reclaim behavior depending on the PV and provisioner.

The fields to recognize are `PersistentVolume; PersistentVolumeClaim; accessModes; resources.requests.storage; storageClassName; reclaimPolicy`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl get pv,pvc -A; kubectl describe pvc CLAIM -n NAMESPACE; kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A Pending claim may have no compatible PV or provisioner, or may wait for a consuming Pod due to volume binding mode. Inspect events and the StorageClass.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

A PVC is a namespaced request; a PV represents storage. Binding is one-to-one and considers capacity, access mode, volume mode, and storage class. `ReadWriteOnce` means one node and can still allow multiple Pods on that node; `ReadWriteOncePod` is the single-Pod mode for supported CSI drivers. Deleting a claim can trigger different reclaim behavior depending on the PV and provisioner.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Persistent Volumes](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
