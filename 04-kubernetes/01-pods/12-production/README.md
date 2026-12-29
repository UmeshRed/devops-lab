# Production Pod operations

## Scheduling and capacity

The scheduler uses resource requests when choosing a node. Include realistic requests for every container. If a container has no memory limit, it may consume node memory; if its limit is too low, it can be killed. If a CPU limit is too restrictive, the process may be throttled. Use observed load and service objectives to choose values.

## Health and traffic

Readiness controls whether the Pod should receive regular Service traffic. Liveness should detect a condition the process cannot recover from. A startup probe can give a slow application time to initialize before the other probes begin. Poorly designed liveness checks can restart healthy processes during dependency or load incidents.

## Security

- Use approved images and pin production releases by digest.
- Set `runAsNonRoot`, a read-only root filesystem, and dropped capabilities where compatible with the image.
- Avoid privileged mode and host namespaces unless a reviewed node-level requirement demands them.
- Use least-privilege ServiceAccounts and RBAC; do not mount API credentials when the container does not need them.
- Put credentials in a managed Secret workflow, not image layers or plain text in a manifest.
- Apply namespace Pod Security standards and network policy appropriate to the workload.

## Shutdown and disruption

When a Pod is deleted, Kubernetes begins graceful termination and sends a signal to the container. The application should stop accepting new work and finish or hand off in-flight work within the grace period. `preStop` hooks can help coordinate shutdown, but they consume time from the termination grace period.

A PodDisruptionBudget can limit some voluntary disruptions to a group of controller-managed Pods. It does not stop every involuntary failure and is not a replacement for sufficient replicas or failure-domain placement.

## Observability

Track Pod readiness, restart count, OOM kills, resource saturation, scheduling latency, and application-level errors. Events are useful during investigation but are not a durable metrics or logging system. Centralize logs and metrics before relying on them for an incident.

## Alternatives

Use a Deployment for replaceable stateless service Pods, a StatefulSet for stable identity or ordered storage, a DaemonSet for node agents, and a Job for finite tasks. Pods are the building block; controllers encode the desired lifecycle.
