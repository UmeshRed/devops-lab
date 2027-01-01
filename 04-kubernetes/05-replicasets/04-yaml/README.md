# Replicasets: YAML example

## A ReplicaSet that maintains two Pods

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web
  labels:
    app: web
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
```

## Inspect and verify

```sh
kubectl apply -f replicaset.yaml; kubectl get rs,pods -l app=web; kubectl delete pod -l app=web --wait=false
```

Save the manifest as `replicasets.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f replicasets.yaml` after confirming that the referenced API and dependencies exist.
