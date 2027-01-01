# Persistent Volumes: YAML example

## A PVC and Pod; the claim uses the cluster default StorageClass

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: storage-consumer
spec:
  containers:
    - name: app
      image: busybox:1.38.0
      command: ["sh", "-c", "echo durable-marker > /data/marker.txt; sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: app-data
```

`ReadWriteOnce` is a node-level mount mode, not a guarantee that only one Pod can use the claim. `ReadWriteOncePod` is the single-Pod mode when the CSI driver and sidecars support it.

This claim uses the cluster default StorageClass. If no default exists, the claim remains Pending; inspect `kubectl get storageclass` and set an available class only after checking its reclaim and topology behavior. PVC deletion can have data consequences.

## Inspect and verify

```sh
kubectl get pvc,pv; kubectl describe pvc app-data; kubectl get pod storage-consumer; kubectl exec pod/storage-consumer -- cat /data/marker.txt
```

Save the manifest as `persistent-volumes.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f persistent-volumes.yaml` after confirming that the referenced API and dependencies exist.
