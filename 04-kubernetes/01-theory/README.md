# Kubernetes theory

## Control plane and node responsibilities

The control plane exposes the Kubernetes API, stores cluster state, schedules new Pods, and runs controllers. Worker nodes run kubelets and container runtimes. A kubelet starts containers for Pods assigned to its node and reports status. Networking plugins and storage drivers provide capabilities that Kubernetes integrates through APIs.

```mermaid
flowchart TD
  Client[kubectl or controller] --> API[API server]
  API <--> Store[(etcd)]
  Scheduler[Scheduler] --> API
  Controllers[Controllers] --> API
  API --> KubeletA[Kubelet on node A]
  API --> KubeletB[Kubelet on node B]
  KubeletA --> PodsA[Pods]
  KubeletB --> PodsB[Pods]
```

## Desired state and reconciliation

An API object has a specification and observed status. A controller repeatedly compares them and takes corrective action. If a Deployment requests three replicas but only two match, its ReplicaSet creates another Pod. This is why Kubernetes is declarative: the request remains active after the original command ends.

## Object composition

Pods are the scheduling unit. Deployments manage ReplicaSets; Services select ready Pods; ConfigMaps and Secrets provide configuration; volumes provide files or storage. The API server validates objects, but controllers and node agents carry out the work asynchronously.

## What Kubernetes does not guarantee

A running container is not necessarily ready, three replicas are not necessarily on three nodes, and a rollout is not proof of correct application behavior. Health checks, capacity, traffic management, security controls, monitoring, and recovery design remain the team's responsibility.

## References

- [Kubernetes architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
