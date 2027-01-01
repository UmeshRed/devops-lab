# Vertical Pod Autoscaler: diagrams

## Resource and reconciliation path

```mermaid
flowchart LR
  User[Operator or GitOps] --> API[API server: autoscaling.k8s.io/v1 (add-on API; verify installed version)]
  API --> Desired[Desired Vertical Pod Autoscaler object]
  Desired --> Controller[Relevant controller or add-on]
  Controller --> Runtime[Pods, storage, or network behavior]
  Runtime --> Status[Status and events]
  Status --> User
```

## Reading the diagram

The API object is the request. The responsible controller or add-on performs work, and status plus events provide evidence. The runtime result can still depend on the scheduler, node, network plugin, storage driver, or application.
