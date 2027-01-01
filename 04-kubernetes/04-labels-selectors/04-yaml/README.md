# Labels Selectors: YAML example

## A labelled Pod selected by a Service

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-one
  labels:
    app.kubernetes.io/name: web
    app.kubernetes.io/instance: lesson
spec:
  containers:
    - name: web
      image: nginx:1.31.11-alpine
      ports:
        - name: http
          containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app.kubernetes.io/name: web
    app.kubernetes.io/instance: lesson
  ports:
    - name: http
      port: 80
      targetPort: http
```

## Inspect and verify

```sh
kubectl apply -f labels-service.yaml; kubectl get endpointslices -l kubernetes.io/service-name=web
```

Save the manifest as `labels-selectors.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f labels-selectors.yaml` after confirming that the referenced API and dependencies exist.
