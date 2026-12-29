# Diagrams: Monitoring

This section teaches diagrams for Monitoring. Use the [module guide](../README.md) for the larger system model.

## System flow

```mermaid
flowchart LR
  Intent[Desired outcome] --> Tool[Monitoring]
  Tool --> Target[System or service]
  Target --> Signal[Observed result]
  Signal --> Review[Review and next action]
```

Metrics summarize numeric behavior, logs record events, and traces connect spans across a request path.

The diagram includes the observation and review step because automation alone does not prove a useful result.
