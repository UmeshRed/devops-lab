# Multi-container Pods in real systems

Sidecars are useful when a helper must be close to one application instance. A local proxy can terminate or establish connections for the app; a helper can render configuration or refresh shared files; a telemetry sidecar can forward local signals when the platform requires that model.

This coupling trades convenience for shared scheduling, rollout, resource, and failure boundaries. Every sidecar consumes node resources and expands the Pod's attack surface. Teams should identify the owner of each container and define what happens if the helper is unavailable.

Modern platforms may provide some helper behavior outside the Pod. Compare a sidecar with a node agent, managed proxy, or platform-level telemetry collector before choosing.
