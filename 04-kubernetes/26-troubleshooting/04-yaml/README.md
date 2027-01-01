# Troubleshooting: YAML example

## A deliberately unmatched selector demonstrates an empty Service endpoint set

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api
  labels:
    app: api
spec:
  containers:
    - name: api
      image: nginx:1.31.11-alpine
      ports:
        - name: http
          containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector:
    app: api-v2
  ports:
    - name: http
      port: 80
      targetPort: http
```

This is intentionally misconfigured for a disposable lab: the Service selector does not match the Pod. Confirm there are no EndpointSlice endpoints, change the selector to `app: api`, and verify the endpoint appears. Do not leave the broken Service deployed.

## Inspect and verify

```sh
kubectl get pods --show-labels; kubectl get endpointslices -l kubernetes.io/service-name=api
```

Save the manifest as `troubleshooting.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f troubleshooting.yaml` after confirming that the referenced API and dependencies exist.
