# Diagrams: Kubernetes

This section teaches diagrams for Kubernetes. Use the [module guide](../README.md) for the larger system model.

## System flow

```mermaid
flowchart LR
  Intent[Desired outcome] --> Tool[Kubernetes]
  Tool --> Target[System or service]
  Target --> Signal[Observed result]
  Signal --> Review[Review and next action]
```

Kubernetes stores desired state in API objects and controllers reconcile actual state toward that request.

The diagram includes the observation and review step because automation alone does not prove a useful result.
