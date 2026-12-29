# Pod diagrams

## What lives inside a Pod

```mermaid
flowchart LR
  subgraph Pod[One Pod on one node]
    Net[Shared network namespace and Pod IP]
    App[Application container]
    Sidecar[Optional sidecar]
    Volume[(Shared mounted volume)]
    App --- Net
    Sidecar --- Net
    App --- Volume
    Sidecar --- Volume
  end
  Node[Worker node] --> Pod
```

Containers in a Pod share networking and may mount the same volume. They do not share one process filesystem automatically; a shared file path requires a mounted volume.

## Lifecycle steps

```text
1. API server accepts the Pod specification
2. Scheduler binds the Pod to one node
3. That node's kubelet prepares networking and storage
4. Container runtime creates and starts the containers
5. Kubelet reports status and runs configured probes
6. The Pod is Ready only when its readiness conditions pass
7. Termination sends a graceful stop signal, then enforces the deadline
```

The Pod object is not migrated to another node. A controller creates a replacement Pod when the desired workload needs one.
