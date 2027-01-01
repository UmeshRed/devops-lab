# Security Context: YAML example

## A non-root Pod with a read-only root filesystem and a writable temporary mount

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: restricted-web
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: web
      image: nginx:1.31.11-alpine
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
```

## Inspect and verify

```sh
kubectl get pod restricted-web; kubectl describe pod restricted-web; kubectl exec restricted-web -- id
```

Save the manifest as `security-context.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f security-context.yaml` after confirming that the referenced API and dependencies exist.
