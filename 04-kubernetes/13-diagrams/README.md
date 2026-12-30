# Kubernetes architecture diagrams

## Request and reconciliation path

```mermaid
flowchart TD
  Client[kubectl or user] --> API[API server]
  API <--> ETCD[(etcd desired state)]
  API --> Scheduler[Scheduler binds new Pods]
  API --> Controller[Controllers reconcile objects]
  Scheduler --> Node[Worker node]
  Controller --> Deployment[Deployment]
  Deployment --> RS[ReplicaSet]
  RS --> Pod[Pod]
  Node --> Kubelet[Kubelet and runtime]
  Kubelet --> Pod
  Service[Service] --> ReadyPod[Ready Pod endpoints]
```

## A rollout in steps

```text
1. Update Deployment Pod template
2. Controller creates a new ReplicaSet
3. New Pods are scheduled and started
4. Readiness succeeds for new Pods
5. Old ReplicaSet scales down within strategy limits
6. Service endpoint set tracks ready Pods
```

Each stage can fail independently. Use conditions and events to identify where progress stopped.
