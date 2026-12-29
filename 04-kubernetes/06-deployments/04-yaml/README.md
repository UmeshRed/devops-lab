# Deployment YAML

Save as `deployment.yaml`. Comments on the manifest explain each field and value.

```yaml
apiVersion: apps/v1 # Stable API group and version for Deployments.
kind: Deployment # Resource type that manages replicated Pods.
metadata:
  name: web # Name used in kubectl commands.
  labels:
    app: web # Label for grouping and selecting this application.
spec:
  replicas: 3 # Desired count of matching Pods.
  revisionHistoryLimit: 5 # Number of old ReplicaSets kept for rollback.
  selector:
    matchLabels:
      app: web # Must match the Pod template label below.
  template: # Blueprint copied for every new Pod.
    metadata:
      labels:
        app: web # Required match for the Deployment selector.
    spec:
      containers:
        - name: web # Container name in each Pod.
          image: nginx:1.31.11-alpine # Explicit NGINX version for the lab.
          imagePullPolicy: IfNotPresent # Reuse a cached copy of this tag.
          ports:
            - name: http # Name used by the probe and a future Service.
              containerPort: 80 # Port NGINX listens on in the container.
          readinessProbe:
            httpGet:
              path: / # Check that the HTTP root responds.
              port: http # Resolve the named container port above.
            periodSeconds: 5 # Repeat readiness checks every five seconds.
          resources:
            requests:
              cpu: 50m # Reserve 0.05 CPU core for scheduling.
              memory: 64Mi # Reserve 64 MiB for scheduling.
            limits:
              cpu: 250m # Cap CPU bursts at 0.25 core.
              memory: 128Mi # Container is terminated if it exceeds this limit.
```

The hierarchy matters: container settings belong below `template.spec.containers`; labels used for matching belong in `template.metadata.labels`. YAML indentation defines that hierarchy.

Requests influence where a Pod can schedule. Limits constrain runtime use. These numbers are lab values, not production sizing guidance. A container repeatedly exceeding its memory limit is usually killed and restarted; inspect its events and previous logs.

The `IfNotPresent` policy works well with a versioned tag during a lab. Production releases should pin an approved immutable image digest so the same manifest cannot resolve to different bytes later.
