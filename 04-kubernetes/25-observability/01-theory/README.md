# Observability: theory

Use metrics, logs, traces, events, and health signals to understand workload behavior.

## Controller and resource model

Kubernetes exposes object status and events, but application telemetry requires instrumentation and a collection pipeline. Probes control readiness or restart behavior; they are not service-level monitoring.

The important API fields are `conditions; events; metrics; logs; traces; startupProbe; readinessProbe; livenessProbe`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
