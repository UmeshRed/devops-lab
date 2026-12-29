# Diagrams: AWS

This section teaches diagrams for AWS. Use the [module guide](../README.md) for the larger system model.

## System flow

```mermaid
flowchart LR
  Intent[Desired outcome] --> Tool[AWS]
  Tool --> Target[System or service]
  Target --> Signal[Observed result]
  Signal --> Review[Review and next action]
```

AWS APIs authorize requests through identities, policies, resource boundaries, and organization controls.

The diagram includes the observation and review step because automation alone does not prove a useful result.
