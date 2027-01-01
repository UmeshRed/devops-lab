# Storage Classes: YAML example

## A claim names a StorageClass that must already exist in the cluster

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: reports
spec:
  storageClassName: standard
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
```

`standard` is an example of a class name, not a built-in Kubernetes class. Replace it with a name returned by `kubectl get storageclass`; the cluster administrator and storage driver determine supported provisioner parameters.

## Inspect and verify

```sh
kubectl get storageclass; kubectl describe storageclass standard; kubectl describe pvc reports
```

Save the manifest as `storage-classes.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f storage-classes.yaml` after confirming that the referenced API and dependencies exist.
