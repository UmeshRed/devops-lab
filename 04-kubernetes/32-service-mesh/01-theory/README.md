# Service Mesh: theory

Understand the architecture and operating costs of adding a managed service-to-service data plane.

## Controller and resource model

A mesh typically combines workload identity, traffic policy, encryption, and telemetry through proxies or node-level data-plane components. It adds dependencies and can change retries, timeouts, and failure behavior.

The important API fields are `identity; mTLS; traffic policy; gateways; telemetry; control-plane health`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
