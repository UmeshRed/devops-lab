# Resource Management: YAML example

## A Deployment with measured-looking but intentionally modest lab resources

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:1.31.11-alpine
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
```

These resource values are a small lab starting point, not a production recommendation. Size requests and limits from measurements and application behavior.

## Inspect and verify

```sh
kubectl describe pod -l app=web; kubectl top pods -l app=web
```

Save the manifest as `resource-management.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f resource-management.yaml` after confirming that the referenced API and dependencies exist.
