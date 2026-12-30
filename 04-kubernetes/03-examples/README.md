# Kubernetes examples

## A request path

1. A user reaches a Service name, not an individual Pod IP.
2. The Service selector identifies matching Pod labels.
3. EndpointSlices represent endpoints for the Service.
4. Readiness controls which Pods are treated as ready endpoints.
5. A Deployment and its ReplicaSet keep the requested Pod count.

## Example object relationship

```mermaid
flowchart LR
  Deployment --> ReplicaSet
  ReplicaSet --> PodA[Pod app=web]
  ReplicaSet --> PodB[Pod app=web]
  Service -->|selector app=web| PodA
  Service -->|selector app=web| PodB
```

The selector on the Deployment and the selector on the Service have different jobs: one controls ownership; the other controls traffic endpoints.

## Choose the right object

| Need | Object |
| --- | --- |
| Run an application container group | Pod |
| Keep interchangeable replicas and roll out versions | Deployment |
| Provide a stable in-cluster endpoint | Service |
| Supply non-secret settings | ConfigMap |
| Supply sensitive settings under access controls | Secret |
| Give containers files or storage | Volume and, when persistent, a PVC |

## Continue

Use the complete [Pod](../01-pods/README.md) and [Deployment](../06-deployments/README.md) examples to see manifests and expected results.
