# Pods

A Pod is Kubernetes' smallest unit that can be scheduled onto a node. It wraps one or more containers that share a network identity and can share mounted storage. Most Pods contain one application container.

## Lesson map

| Section | What you will learn |
| --- | --- |
| [Theory](01-theory/README.md) | Why Pods exist, what they share, and how their lifecycle works. |
| [Labs](02-labs/README.md) | Create, inspect, access, and remove a Pod. |
| [Examples](03-examples/README.md) | Common Pod patterns and when to use a controller instead. |
| [YAML](04-yaml/README.md) | Read a Pod manifest field by field. |
| [Commands](05-commands/README.md) | Explain the main `kubectl` commands and flags. |
| [Cheat sheets](06-cheatsheets/README.md) | Keep a compact create-inspect-debug-cleanup flow nearby. |
| [Common errors](07-common-errors/README.md) | Connect Pod symptoms to likely causes. |
| [Troubleshooting](08-troubleshooting/README.md) | Follow a repeatable diagnostic sequence. |
| [Interview questions](09-interview-questions/README.md) | Practice beginner through SRE-level questions. |
| [Real-world use](10-real-world/README.md) | Understand where the Pod abstraction helps. |
| [Best practices](11-best-practices/README.md) | Build Pods that are safer and easier to operate. |
| [Production](12-production/README.md) | Plan resources, security, probes, and graceful shutdown. |
| [Diagrams](13-diagrams/README.md) | Visualize scheduling, startup, and container sharing. |
| [References](14-references/README.md) | Continue with official Kubernetes docs. |

## Explain it simply

Imagine a small delivery van. It can carry one delivery worker or a tightly connected crew. Everyone in the van travels together, shares the same route, and leaves when the van is retired. A Kubernetes Pod is similar: its containers are placed together, share one Pod IP, and have one lifecycle.

Usually, one main container belongs in one Pod. Add another container only when it must share the Pod's network or storage and needs to start and stop with the main container. A logging helper or local proxy can be a sidecar; an unrelated application should usually be a separate Pod.

## How a Pod starts

```mermaid
sequenceDiagram
    participant U as User or controller
    participant A as API server
    participant S as Scheduler
    participant K as Kubelet on selected node
    participant C as Container runtime
    U->>A: Create Pod specification
    A-->>U: Pod object accepted
    S->>A: Watch for unscheduled Pods
    S->>A: Bind Pod to a suitable node
    K->>A: Observe Pod assigned to this node
    K->>C: Prepare sandbox, volumes, and containers
    C-->>K: Container state and health
    K->>A: Report Pod status and conditions
```

The API server stores the Pod specification. The scheduler chooses a node once. The kubelet on that node asks the container runtime to start the containers and reports status. A Pod is not a tiny virtual machine: containers in a Pod share the Pod network namespace, so they can communicate over `localhost` and must not claim the same port.

## Lifecycle at a glance

```text
Pending → Running → Succeeded
                  ↘ Failed
```

`Pending` includes waiting for scheduling, image download, or setup. `Running` means the Pod is bound and at least one primary container has started; it does not mean the application is ready. `Succeeded` means all containers finished successfully. `Failed` means all containers finished and at least one failed, or the Pod was terminated in a failure state. A status can also be `Unknown` when Kubernetes cannot determine it, often because node communication is lost.

Container state (`Waiting`, `Running`, or `Terminated`) is different from Pod phase. Inspect both when debugging.

## A Pod is replaceable

Pods have unique identities and are designed to be ephemeral. A standalone Pod is not automatically recreated if it is deleted or its node is lost. A Deployment or another workload controller creates replacement Pods and maintains a desired count. Use a standalone Pod for learning or one-off debugging; use a controller for an application that must stay available.

## Hands-on start

Use the full [Pod lab](02-labs/README.md) and its [annotated manifest](04-yaml/README.md). Before applying anything, check `kubectl config current-context` so you know which cluster will receive the Pod.

## Production perspective

Production reliability depends on more than a Pod being `Running`: use accurate readiness and liveness probes, realistic resource requests, least-privilege security settings, graceful shutdown, and a controller with suitable replica placement. See [production guidance](12-production/README.md).

## Summary

A Pod groups containers that need a shared network identity and lifecycle. Kubernetes schedules the Pod to one node, and that Pod stays associated with that node for its lifetime. The Pod abstraction is useful, but applications generally rely on higher-level controllers to replace failed or outdated Pods.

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
