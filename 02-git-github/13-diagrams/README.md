# Diagrams: Git and GitHub

This section teaches diagrams for Git and GitHub. Use the [module guide](../README.md) for the larger system model.

## System flow

```mermaid
flowchart LR
  Intent[Desired outcome] --> Tool[Git and GitHub]
  Tool --> Target[System or service]
  Target --> Signal[Observed result]
  Signal --> Review[Review and next action]
```

The working tree contains edits, the index stages a snapshot, and commits form directed history.

The diagram includes the observation and review step because automation alone does not prove a useful result.
