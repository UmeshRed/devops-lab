# Observability: YAML example

## A startup, readiness, and liveness probe with separate purposes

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
          ports:
            - name: http
              containerPort: 80
          startupProbe:
            httpGet: {path: /, port: http}
            periodSeconds: 5
            failureThreshold: 12
          readinessProbe:
            httpGet: {path: /, port: http}
            periodSeconds: 5
          livenessProbe:
            httpGet: {path: /, port: http}
            periodSeconds: 10
```

The example demonstrates probes, not a complete observability stack. Add metrics, logs, and traces through the cluster’s selected collection pipeline. Probe endpoints must represent the application’s actual startup, readiness, and deadlock semantics.

## Inspect and verify

```sh
kubectl describe deployment web; kubectl get events --sort-by=.metadata.creationTimestamp
```

Save the manifest as `observability.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f observability.yaml` after confirming that the referenced API and dependencies exist.
