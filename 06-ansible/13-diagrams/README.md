# Diagrams: Ansible

This section teaches diagrams for Ansible. Use the [module guide](../README.md) for the larger system model.

## System flow

```mermaid
flowchart LR
  Intent[Desired outcome] --> Tool[Ansible]
  Tool --> Target[System or service]
  Target --> Signal[Observed result]
  Signal --> Review[Review and next action]
```

Inventory selects hosts; plays target groups; tasks call modules to move hosts toward requested state.

The diagram includes the observation and review step because automation alone does not prove a useful result.
