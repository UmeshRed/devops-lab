# Diagrams: GitHub Actions

This section teaches diagrams for GitHub Actions. Use the [module guide](../README.md) for the larger system model.

## System flow

```mermaid
flowchart LR
  Intent[Desired outcome] --> Tool[GitHub Actions]
  Tool --> Target[System or service]
  Target --> Signal[Observed result]
  Signal --> Review[Review and next action]
```

A workflow reacts to events, jobs run on runners, and steps execute in order inside each job.

The diagram includes the observation and review step because automation alone does not prove a useful result.
