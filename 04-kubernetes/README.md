# Kubernetes

Kubernetes runs and coordinates containerized applications across a group of machines. It helps teams describe the state they want and keeps working toward that state when Pods fail, machines change, or a new application version is released.

## Chapter map

These topics form a sensible learning order, from a single Pod to managing an application rollout:

1. [Pods](01-pods/README.md) — the smallest unit Kubernetes schedules.
2. [Multi-container Pods](02-multi-container-pods/README.md) — when tightly related containers need to share a lifecycle.
3. [Init containers](03-init-containers/README.md) — setup work that must finish before application containers start.
4. [Volumes](04-volumes/README.md) — files and storage that containers can access.
5. [ConfigMaps](05-configmaps/README.md) — non-secret configuration supplied to an application.
6. [Deployments](06-deployments/README.md) — keeping a replicated application available and changing its version safely.

## The main idea

Think of a Deployment as a staffing plan for a service. You ask for three healthy workers. Kubernetes creates them, checks whether they are ready, and replaces one if it disappears. When you change the application version, Kubernetes gradually moves work to the new workers.

```mermaid
flowchart TD
    You[You declare desired state] --> API[Kubernetes API server]
    API --> D[Deployment controller]
    D --> RS[ReplicaSet: maintain the requested count]
    RS --> P1[Pod]
    RS --> P2[Pod]
    RS --> P3[Pod]
    P2 -. unhealthy or deleted .-> R[Replacement Pod]
    RS --> R
```

The API server stores the requested state. Controllers compare that request with what is running and make changes until the two match. A Deployment manages ReplicaSets; a ReplicaSet maintains the requested number of matching Pods.

## What comes next

Continue with Services to give Pods a stable network address, then learn configuration, storage, workload controllers, security, observability, and cluster operations. The complete curriculum will grow as each topic gets a useful lesson rather than an empty directory.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

## Numbered learning sections

| Section |
| --- |
| [Theory](01-theory/README.md) |
| [Labs](02-labs/README.md) |
| [Examples](03-examples/README.md) |
| [YAML](04-yaml/README.md) |
| [Commands](05-commands/README.md) |
| [Cheat sheets](06-cheatsheets/README.md) |
| [Common errors](07-common-errors/README.md) |
| [Troubleshooting](08-troubleshooting/README.md) |
| [Interview questions](09-interview-questions/README.md) |
| [Real-world](10-real-world/README.md) |
| [Best practices](11-best-practices/README.md) |
| [Production](12-production/README.md) |
| [Diagrams](13-diagrams/README.md) |
| [References](14-references/README.md) |
