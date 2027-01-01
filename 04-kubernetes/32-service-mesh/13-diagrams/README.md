# Service Mesh: architecture diagram

```mermaid
flowchart LR
  AppA[Client application] --> SideA[Client data plane]
  SideA -->|identity and policy| SideB[Server data plane]
  SideB --> AppB[Server application]
  Control[Mesh control plane] --> SideA
  Control --> SideB
  SideA --> Telemetry[Telemetry pipeline]
  SideB --> Telemetry
```

This is a conceptual request path; real meshes may use proxies, node agents, or other data-plane designs. Identify retries, timeouts, identity, and bypass paths in the selected implementation before operating it.
