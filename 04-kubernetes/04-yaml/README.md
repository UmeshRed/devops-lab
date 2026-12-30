# Kubernetes YAML

Kubernetes manifests are YAML encodings of API objects. YAML indentation defines structure, while Kubernetes schema validation determines whether fields are supported and correctly typed.

## Read a small Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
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
```

- `apiVersion` and `kind` identify the API schema and object type.
- `metadata` names the API object and can attach labels or annotations.
- `spec` describes desired state.
- `selector` identifies Pods managed by the Deployment; it must match template labels.
- `template` is the Pod blueprint copied for each replica.

## Validate before applying

Use `kubectl apply --dry-run=client -f file.yaml` to check local object construction. A server-side dry run can also ask the API server to validate admission and schema without persisting the object: `kubectl apply --dry-run=server -f file.yaml`. Neither command proves that the workload will run successfully.

For production, review the diff and target context. Never put real credentials in a manifest committed to source control.
