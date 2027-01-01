# Configmaps: YAML example

## Non-secret settings injected as environment and mounted file

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-settings
data:
  LOG_LEVEL: info
  page.html: |
    <!doctype html>
    <title>Configured by a ConfigMap</title>
    <h1>ConfigMap mounted content</h1>
---
apiVersion: v1
kind: Pod
metadata:
  name: configmap-web
spec:
  containers:
    - name: web
      image: nginx:1.31.11-alpine
      env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: web-settings
              key: LOG_LEVEL
      volumeMounts:
        - name: page
          mountPath: /usr/share/nginx/html
          readOnly: true
  volumes:
    - name: page
      configMap:
        name: web-settings
        items:
          - key: page.html
            path: index.html
```

## Inspect and verify

```sh
kubectl get configmap web-settings -o yaml; kubectl exec pod/configmap-web -- printenv LOG_LEVEL
```

Save the manifest as `configmaps.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f configmaps.yaml` after confirming that the referenced API and dependencies exist.
