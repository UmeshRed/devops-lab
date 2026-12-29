# Deployment diagrams

## Reconciliation loop

```mermaid
flowchart TD
    A[Manifest says three replicas] --> B[API server stores desired state]
    B --> C[Deployment controller compares state]
    C --> D[ReplicaSet creates or removes Pods]
    D --> E[Scheduler places Pods on nodes]
    E --> F[Kubelet starts containers]
    F --> G{Readiness succeeds?}
    G -- yes --> H[Pod becomes available]
    G -- no --> I[Pod stays out of ready count]
    H --> C
    I --> C
```

## Rolling update

```mermaid
sequenceDiagram
    participant O as Operator or pipeline
    participant D as Deployment
    participant N as New ReplicaSet
    participant P as Pods
    O->>D: Apply changed Pod template
    D->>N: Create new ReplicaSet
    N->>P: Start new Pods
    P-->>N: Readiness results
    N-->>D: Updated replicas become available
    D->>P: Reduce old replicas within strategy limits
    D-->>O: Rollout completes or reports stalled progress
```

If readiness never succeeds, the new Pods do not become available. If they cannot schedule, inspect capacity and placement events before changing the rollout strategy.
