# Service Mesh: configuration is implementation-specific

There is no Kubernetes core Service Mesh object. A mesh may use custom resources, sidecar injection labels, Gateway API resources, or node-level data-plane configuration. Those schemas and installation steps depend on the chosen implementation and version.

## Review the data path before copying YAML

Map the client, data plane, server, identity policy, and telemetry path. Then use the documentation for the installed mesh to configure one feature at a time. Validate generated or rendered resources and check whether the workload is enrolled in the mesh.

## Operational questions

- Which traffic is captured, and which traffic bypasses the mesh?
- How are retries and timeouts bounded?
- What happens during control-plane or proxy failure?
- Which identity and policy apply to each workload?

```sh
kubectl get pods -A
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

- [Istio concepts](https://istio.io/latest/docs/concepts/what-is-istio/)
- [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/)
