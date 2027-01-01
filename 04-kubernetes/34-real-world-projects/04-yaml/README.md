# Real World Projects: YAML example

## A small stateless web tier with explicit resource bounds and health checks

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-settings
data:
  APP_MODE: learning
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
        - name: web
          image: nginx:1.31.11-alpine
          env:
            - name: APP_MODE
              valueFrom:
                configMapKeyRef: {name: web-settings, key: APP_MODE}
          ports:
            - name: http
              containerPort: 80
          resources:
            requests: {cpu: 50m, memory: 64Mi}
            limits: {cpu: 250m, memory: 128Mi}
          readinessProbe:
            httpGet: {path: /, port: http}
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector: {app: web}
  ports:
    - name: http
      port: 80
      targetPort: http
```

This stateless example has no external ingress, persistent database, NetworkPolicy, or backup. Add those only when the project requirements call for them; document who operates each dependency.

## Inspect and verify

```sh
kubectl rollout status deployment/web; kubectl get deployment,service web; kubectl get pods -l app=web
```

Save the manifest as `real-world-projects.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f real-world-projects.yaml` after confirming that the referenced API and dependencies exist.
