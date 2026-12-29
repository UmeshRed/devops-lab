# Diagrams: Docker

This section teaches diagrams for Docker. Use the [module guide](../README.md) for the larger system model.

## System flow

```mermaid
flowchart LR
  Intent[Desired outcome] --> Tool[Docker]
  Tool --> Target[System or service]
  Target --> Signal[Observed result]
  Signal --> Review[Review and next action]
```

An image is a layered filesystem plus runtime metadata; a container is an isolated process created from it.

The diagram includes the observation and review step because automation alone does not prove a useful result.
