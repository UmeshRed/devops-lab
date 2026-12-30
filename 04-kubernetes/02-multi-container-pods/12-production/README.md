# Multi-container Pods in production

## Resource and scheduling

The Pod's effective requests include all its containers. A sidecar can prevent scheduling or push a node into pressure even if the main app is small. Measure steady-state and peak behavior, then leave headroom for rollout and node failure.

## Probes and dependency behavior

Readiness should represent whether the Pod can serve its intended workload. Decide explicitly whether a helper is required. Avoid making liveness depend on a remote service; repeated restarts during a dependency outage can worsen the incident.

## Security

Sidecars share Pod networking and may access shared volumes. Mount only required paths, avoid sharing credential directories, drop capabilities, run as non-root where supported, and scope ServiceAccount permissions. A helper with excessive permissions can expose the main app's data.

## Rollout and termination

The containers update with the Pod as a unit. Coordinate sidecar and app versions, termination signals, pre-stop work, and the Pod grace period. Observe sidecar resource usage, restart count, and effect on app latency.
