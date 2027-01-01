# Storage Classes

Describe dynamic volume provisioning and the policy chosen by a PVC.

## Mental model

A StorageClass names a CSI or other provisioner and may define parameters, reclaim policy, and binding timing. Those values are driver-specific; Kubernetes does not provide one universal storage backend.

The fields to recognize are `provisioner; parameters; reclaimPolicy; volumeBindingMode; allowVolumeExpansion`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl get storageclass; kubectl describe storageclass CLASS; kubectl get pvc -A
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A default StorageClass can provision unexpected storage. A PVC may remain Pending when the provisioner is absent, parameters are invalid, or topology cannot satisfy the workload.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

A StorageClass names a CSI or other provisioner and may define parameters, reclaim policy, and binding timing. Those values are driver-specific; Kubernetes does not provide one universal storage backend.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Storage Classes](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
