# Istio: theory

Configure service networking, identity, traffic policy, and telemetry with the installed Istio data plane and control plane.

## Controller and resource model

Istio behavior depends on deployment mode and release. Sidecar and ambient modes have different data paths. Istio custom resources are reconciled by Istio components and must match installed CRDs.

The important API fields are `Gateway; VirtualService; DestinationRule; PeerAuthentication; AuthorizationPolicy`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
