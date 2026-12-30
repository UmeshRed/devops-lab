# Kubernetes production operations

## Availability and capacity

Choose replicas based on traffic and failure tolerance, then spread them across nodes or zones. Requests inform scheduling; cluster headroom must cover rollouts and failures. PodDisruptionBudgets constrain some voluntary disruptions but do not prevent node failures.

## Security

Use least-privilege RBAC, approved images, non-root containers where possible, restricted capabilities, resource quotas, network policies, encrypted Secret storage, and a controlled admission policy. A namespace is an administrative boundary, not automatically a strong security boundary.

## Delivery and recovery

Use reviewed manifests, readiness-aware rollouts, clear max-surge/unavailable choices, and rollback records. Database changes and external side effects may make an application rollback unsafe; plan compatible migrations.

## Observability

Track request success, latency, saturation, rollout progress, restart count, scheduling delays, and dependency health. Collect events, logs, metrics, and traces centrally. Alert on service objectives and user impact.

## Disaster recovery

Back up cluster configuration and persistent data, test restore procedures, document recovery time and recovery point targets, and practice failures. A replicated workload does not replace data backups.
