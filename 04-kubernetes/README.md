# Kubernetes

Kubernetes runs and coordinates containerized applications across a group of machines. It helps teams describe the state they want and keeps working toward that state when Pods fail, machines change, or a new application version is released.

## Chapter map

Learn the object model first, then add networking, configuration, and storage before studying application rollouts:

1. [Pods](01-pods/README.md) — the smallest unit Kubernetes schedules.
2. [Multi-container Pods](02-multi-container-pods/README.md) — when tightly related containers need to share a lifecycle.
3. [Init containers](03-init-containers/README.md) — setup work that must finish before application containers start.
4. [Labels and selectors](04-labels-selectors/README.md) — group objects and choose matching Pods.
5. [ReplicaSets](05-replicasets/README.md) — maintain a target number of matching Pods.
6. [Deployments](06-deployments/README.md) — manage replicas and roll out application revisions.
7. [Services](07-services/README.md) — give changing Pods a stable network address.
8. [ConfigMaps](08-configmaps/README.md) — provide non-secret configuration.
9. [Secrets](09-secrets/README.md) — provide sensitive values with carefully scoped access.
10. [Volumes](10-volumes/README.md) — share files and connect storage to containers.

These ten chapters establish the core workload, configuration, networking, and storage model. Later chapters cover persistent volumes, storage classes, stateful workloads, security, networking, autoscaling, observability, Helm, and production operations.

11. [Persistent Volumes](11-persistent-volumes/README.md) — request durable storage through claims and understand binding.
12. [Storage Classes](12-storage-classes/README.md) — describe dynamic storage provisioning and policy.
13. [StatefulSets](13-statefulsets/README.md) — operate workloads with stable identity and storage.
14. [DaemonSets](14-daemonsets/README.md) — run node-level agents on eligible nodes.
15. [Jobs](15-jobs/README.md) — run finite tasks to completion.
16. [CronJobs](16-cronjobs/README.md) — schedule repeatable batch work.
17. [Network Policies](17-network-policies/README.md) — control Pod traffic when the network plugin enforces policy.
18. [Ingress](18-ingress/README.md) — route HTTP and HTTPS traffic through a controller.
19. [RBAC](19-rbac/README.md) — grant scoped permissions to users and service accounts.
20. [Security Context](20-security-context/README.md) — configure container and Pod security settings.
21. [Resource Management](21-resource-management/README.md) — set requests, limits, quotas, and capacity expectations.
22. [Horizontal Pod Autoscaler](22-horizontal-pod-autoscaler/README.md) — scale replicas from metrics.
23. [Vertical Pod Autoscaler](23-vertical-pod-autoscaler/README.md) — recommend or adjust workload resource requests.
24. [Cluster Autoscaler](24-cluster-autoscaler/README.md) — adjust node group capacity as scheduling demand changes.
25. [Observability](25-observability/README.md) — connect metrics, logs, traces, and workload health.
26. [Troubleshooting](26-troubleshooting/README.md) — investigate failures from symptoms and evidence.
27. [Production Best Practices](27-production-best-practices/README.md) — prepare workloads for safe operation and recovery.
28. [Helm](28-helm/README.md) — package, render, and manage Kubernetes releases.
29. [Kustomize](29-kustomize/README.md) — compose manifests with bases and overlays.
30. [cert-manager](30-cert-manager/README.md) — automate certificate requests and renewal.
31. [Istio](31-istio/README.md) — configure service networking with Istio.
32. [Service Mesh](32-service-mesh/README.md) — understand mesh architecture and operational trade-offs.
33. [CKA Labs](33-cka-labs/README.md) — practice cluster administration tasks in a disposable environment.
34. [Real-world Projects](34-real-world-projects/README.md) — combine Kubernetes resources into deployable systems.

The complete sequence moves from core objects through storage, security, networking, scaling, operations, and project work.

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

## How the main objects fit together

```mermaid
flowchart LR
  Config[ConfigMap or Secret] --> Pod[Pod template]
  Deployment[Deployment] --> RS[ReplicaSet]
  RS --> Pod
  Pod --> Labels[Labels]
  Service[Service selector] --> Labels
  Volume[Volume or claim] --> Pod
```

A Deployment owns ReplicaSets, which maintain Pods. A Service selects ready Pods by label. ConfigMaps and Secrets supply configuration; volumes expose files or storage to containers. Each object solves a different part of operating the application.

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
