# Observability: examples

## Example: High-cardinality metric labels can overwhelm a metrics system. A liveness probe that fails during a dependency outage can trigger a restart storm.

Kubernetes exposes object status and events, but application telemetry requires instrumentation and a collection pipeline. Probes control readiness or restart behavior; they are not service-level monitoring.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `conditions; events; metrics; logs; traces; startupProbe; readinessProbe; livenessProbe`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `conditions`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
