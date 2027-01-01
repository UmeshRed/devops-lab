# Volumes

## Why Pods need volumes

A container's writable layer is tied to that container instance. A Pod volume gives one or more containers a filesystem path with a defined lifetime and source. Different volume types solve different needs: temporary sharing, mounted configuration, or persistent storage provisioned by the cluster.

## Explain it simply

Containers are workers at a desk. Their private scratch paper disappears when the worker is replaced. A volume is a shared folder or storage cabinet mounted at the desk, with durability determined by the storage type.

```mermaid
flowchart LR
  ContainerA[Container A] --> MountA[Mount path]
  ContainerB[Container B] --> MountB[Mount path]
  MountA --> Volume[(Pod volume)]
  MountB --> Volume
  Volume --> Lifetime[Volume type determines lifetime]
```

## Common volume types

| Type | Lifetime and use |
| --- | --- |
| `emptyDir` | Created for a Pod and removed when the Pod leaves the node; scratch data and container sharing. |
| ConfigMap or Secret volume | Projects configuration keys as files; the object is namespace-scoped. |
| PersistentVolumeClaim | Requests storage whose lifecycle can outlive one Pod, subject to storage class and reclaim policy. |
| `hostPath` | Exposes a node path; tightly couples the Pod to a node and can create security risks. |

## Hands-on lab: shared temporary files

Save this as `volume-demo.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-demo
spec:
  containers:
    - name: writer
      image: busybox:1.38.0
      command: ["sh", "-c", "echo shared-data > /work/message.txt; sleep 3600"]
      volumeMounts:
        - name: scratch
          mountPath: /work
    - name: reader
      image: busybox:1.38.0
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: scratch
          mountPath: /shared
  volumes:
    - name: scratch
      emptyDir: {}
```

Apply and read from the other container:

```bash
kubectl apply -f volume-demo.yaml
kubectl wait --for=condition=Ready pod/volume-demo --timeout=120s
kubectl exec pod/volume-demo -c reader -- cat /shared/message.txt
```

Expected output: `shared-data`. The `-c reader` flag chooses the container. Cleanup with `kubectl delete -f volume-demo.yaml`. The file does not survive Pod deletion because this is `emptyDir`.

## Common errors

If a Pod is stuck in `ContainerCreating`, inspect events for mount or attach failures. `permission denied` may mean the container UID cannot write to the mounted path. A PVC stuck `Pending` may have no matching StorageClass or available provisioner. Use `kubectl describe pod`, `kubectl describe pvc`, and storage events.

## Production guidance

Choose storage based on durability, access mode, performance, backup, encryption, and failure-domain requirements. Understand the PVC's StorageClass and reclaim policy before deleting claims. Avoid `hostPath` for ordinary application data. Set filesystem permissions deliberately and test restore from backup; a persistent volume is not itself a backup.

## Interview questions

1. What is the lifetime of `emptyDir`? The Pod's lifetime on its node.
2. Does a PVC automatically mean replicated or backed-up data? No; durability and recovery depend on the provisioner and backup design.
3. Why can `hostPath` be risky? It exposes node filesystem paths and ties behavior to a specific node.

## References

- [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Configure a Pod to use a volume](https://kubernetes.io/docs/tasks/configure-pod-container/configure-volume-storage/)

## Numbered learning sections

| Section |
| --- |
| [Theory](01-theory/README.md) |
| [Labs](02-labs/README.md) |
| [Examples](03-examples/README.md) |
| [YAML](04-yaml/README.md) |
| [Commands](05-commands/README.md) |
| [Cheat sheets](06-cheatsheets/README.md) |
| [Common errors](07-common-errors/README.md) |
| [Troubleshooting](08-troubleshooting/README.md) |
| [Interview questions](09-interview-questions/README.md) |
| [Real-world](10-real-world/README.md) |
| [Best practices](11-best-practices/README.md) |
| [Production](12-production/README.md) |
| [Diagrams](13-diagrams/README.md) |
| [References](14-references/README.md) |
