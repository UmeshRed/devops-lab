# Diagrams: Linux

This section teaches diagrams for Linux. Use the [module guide](../README.md) for the larger system model.

## System flow

```mermaid
flowchart LR
  Intent[Desired outcome] --> Tool[Linux]
  Tool --> Target[System or service]
  Target --> Signal[Observed result]
  Signal --> Review[Review and next action]
```

The kernel manages processes, memory, filesystems, devices, and network sockets.

The diagram includes the observation and review step because automation alone does not prove a useful result.
