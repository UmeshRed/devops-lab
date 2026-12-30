# Kubernetes best practices

- Use Deployments or other workload controllers for durable workloads instead of hand-managed Pods.
- Set stable, narrow labels and selectors; verify selector matches before rollout.
- Define resource requests from measurements and limits with awareness of throttling and OOM behavior.
- Use readiness to gate traffic and liveness only for recoverable stuck processes.
- Pin approved image artifacts and keep credentials out of images and plain manifests.
- Scope RBAC, disable unused ServiceAccount token mounts, and enforce Pod Security standards.
- Use Services for stable discovery and NetworkPolicies for explicit traffic boundaries.
- Keep storage lifecycle, reclaim policy, backup, and restore expectations explicit.
- Review manifests with diff and use progressive delivery for high-risk services.
- Monitor application symptoms, not just Pod counts.
