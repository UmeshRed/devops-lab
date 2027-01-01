# Horizontal Pod Autoscaler: YAML example

## An HPA uses CPU utilization relative to container requests

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 65
```

This HPA requires a target Deployment named `web`, CPU requests on its containers, and a Metrics API implementation such as metrics-server. The HPA, not a manual `replicas` edit, should own the scale target.

## Inspect and verify

```sh
kubectl describe hpa web; kubectl get hpa web -w
```

Save the manifest as `horizontal-pod-autoscaler.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f horizontal-pod-autoscaler.yaml` after confirming that the referenced API and dependencies exist.
