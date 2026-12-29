# Diagrams: Projects

This section teaches diagrams for Projects. Use the [module guide](../README.md) for the larger system model.

## System flow

```mermaid
flowchart LR
  Intent[Desired outcome] --> Tool[Projects]
  Tool --> Target[System or service]
  Target --> Signal[Observed result]
  Signal --> Review[Review and next action]
```

A portfolio project demonstrates a repeatable path from source change to running service, with evidence of operation and recovery.

The diagram includes the observation and review step because automation alone does not prove a useful result.
