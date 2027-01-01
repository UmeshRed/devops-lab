# Production Best Practices: YAML example

## A production-oriented Deployment template showing availability, placement, and safe probes

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      terminationGracePeriodSeconds: 30
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: api
      containers:
        - name: api
          image: nginx:1.31.11-alpine
          ports:
            - name: http
              containerPort: 80
          resources:
            requests: {cpu: 100m, memory: 128Mi}
            limits: {cpu: 500m, memory: 256Mi}
          readinessProbe:
            httpGet: {path: /, port: http}
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: {drop: ["ALL"]}
```

This is a teaching template, not a production-ready application manifest. Add an application-specific health endpoint, image digest policy, PodDisruptionBudget where appropriate, security admission labels, and tested capacity and failure-domain requirements. `ScheduleAnyway` allows placement when strict spreading cannot be met.

## Inspect and verify

```sh
kubectl rollout status deployment/api; kubectl get pods -l app=api -o wide; kubectl get pdb -A
```

Save the manifest as `production-best-practices.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f production-best-practices.yaml` after confirming that the referenced API and dependencies exist.
