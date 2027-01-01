# Observability: interview questions

## What problem does this resource solve?

Use metrics, logs, traces, events, and health signals to understand workload behavior.

## How does Kubernetes implement the desired state?

Kubernetes exposes object status and events, but application telemetry requires instrumentation and a collection pipeline. Probes control readiness or restart behavior; they are not service-level monitoring.

## Which fields and commands would you inspect first?

Start with `conditions; events; metrics; logs; traces; startupProbe; readinessProbe; livenessProbe` and use: ` kubectl describe pod POD; kubectl logs POD -c CONTAINER --since=10m; kubectl top pods -A `

## What is a common failure mode?

High-cardinality metric labels can overwhelm a metrics system. A liveness probe that fails during a dependency outage can trigger a restart storm.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
