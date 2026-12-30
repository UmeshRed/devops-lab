# Kubernetes in real systems

Kubernetes is useful when teams need a consistent API for scheduling containers, reconciling desired state, service discovery, and workload rollout. It is not automatically the best choice for every application; it introduces cluster operations, networking, policy, and upgrade responsibilities.

## Common architecture patterns

- A stateless API runs in a Deployment; a Service gives it stable in-cluster discovery.
- A database operator may manage StatefulSets and persistent claims when the workload needs stable identity and storage.
- A node-level logging or security agent often runs as a DaemonSet.
- A one-time data transformation usually fits a Job rather than a long-running Deployment.
- A public HTTP route commonly uses an ingress controller or Gateway API implementation in front of Services.

These are patterns, not claims about a specific company's private architecture. Choose a controller based on lifecycle, state, failure handling, and operational ownership.
