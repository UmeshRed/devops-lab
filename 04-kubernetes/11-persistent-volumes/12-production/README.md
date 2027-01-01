# Persistent Volumes: production operations

## Readiness checklist

- **Ownership:** a named team owns the object, its controller, and its external dependencies.
- **Capacity:** requests, limits, node placement, and quotas match measured behavior.
- **Security:** permissions and container access are limited to what this resource requires.
- **Observability:** operators can inspect conditions, events, logs, and user-visible signals.
- **Change safety:** rollout, rollback, and deletion impact are understood.
- **Recovery:** state or data has a tested backup and restore path when applicable.

## Topic-specific operational risk

A Pending claim may have no compatible PV or provisioner, or may wait for a consuming Pod due to volume binding mode. Inspect events and the StorageClass.

Kubernetes object health alone is not proof that the application is healthy. Define a post-change check from the user or dependent system’s point of view.
