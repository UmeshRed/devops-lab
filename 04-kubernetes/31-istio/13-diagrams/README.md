# Istio: diagram

```mermaid
flowchart LR
  User[Traffic policy resources] --> API[API server and Istio CRDs]
  API --> Control[Istio control plane]
  Control --> Proxy[Workload proxy or ambient data plane]
  Client[Client workload] --> Proxy
  Proxy --> Server[Destination workload]
  Proxy --> Telemetry[Metrics, logs, traces]
```

The actual data path depends on sidecar or ambient mode and the installed release. Use the matching version of `istioctl` and inspect proxy configuration when the intended route is absent.
