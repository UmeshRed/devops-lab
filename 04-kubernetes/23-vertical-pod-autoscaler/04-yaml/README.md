# Vertical Pod Autoscaler: YAML example

## VPA recommendation-only policy for an existing Deployment

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: web
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  updatePolicy:
    updateMode: "Off"
```

This is not a built-in Kubernetes resource. Apply it only when the VPA CRDs and controllers are installed and the API version matches that installation. `Off` requests recommendations without changing the target Pods.

## Inspect and verify

```sh
kubectl get vpa web; kubectl describe vpa web
```

Save the manifest as `vertical-pod-autoscaler.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f vertical-pod-autoscaler.yaml` after confirming that the referenced API and dependencies exist.
