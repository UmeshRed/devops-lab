# Volumes: YAML example

## Two containers share a Pod-scoped emptyDir

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-volume
spec:
  containers:
    - name: writer
      image: busybox:1.38.0
      command: ["sh", "-c", "echo shared-file > /work/message.txt; sleep 3600"]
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

## Inspect and verify

```sh
kubectl exec pod/shared-volume -c reader -- cat /shared/message.txt
```

Save the manifest as `volumes.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f volumes.yaml` after confirming that the referenced API and dependencies exist.
