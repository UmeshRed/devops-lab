# Security Context: theory

Set process identity and Linux security controls at Pod and container scope.

## Controller and resource model

Pod-level settings can establish user, group, and filesystem behavior; container-level settings can set capabilities and privilege escalation. Admission policy, runtime, kernel, and volume driver behavior affect enforcement.

The important API fields are `runAsNonRoot; runAsUser; runAsGroup; fsGroup; allowPrivilegeEscalation; capabilities; seccompProfile`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
