# Diagrams: Terraform

This section teaches diagrams for Terraform. Use the [module guide](../README.md) for the larger system model.

## System flow

```mermaid
flowchart LR
  Intent[Desired outcome] --> Tool[Terraform]
  Tool --> Target[System or service]
  Target --> Signal[Observed result]
  Signal --> Review[Review and next action]
```

Terraform compares configuration and state through providers, then proposes infrastructure actions in a plan.

The diagram includes the observation and review step because automation alone does not prove a useful result.
