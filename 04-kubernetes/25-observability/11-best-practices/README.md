# Observability: best practices

- **Make the lifecycle explicit.** Kubernetes exposes object status and events, but application telemetry requires instrumentation and a collection pipeline. Probes control readiness or restart behavior; they are not service-level monitoring.
- **Use the fields intentionally.** Review `conditions; events; metrics; logs; traces; startupProbe; readinessProbe; livenessProbe` and document non-default choices.
- **Make failure visible.** High-cardinality metric labels can overwhelm a metrics system. A liveness probe that fails during a dependency outage can trigger a restart storm.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
