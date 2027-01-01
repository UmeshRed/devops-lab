# Helm: diagram

```mermaid
flowchart LR
  Values[Chart defaults and release values] --> Render[Helm template rendering]
  Chart[Chart metadata and templates] --> Render
  Render --> Review[Rendered Kubernetes manifests]
  Review --> API[API server]
  API --> Controllers[Workload controllers]
  Controllers --> Runtime[Cluster resources]
  Release[Helm release history] <--> Helm[Helm CLI]
  Helm --> Render
```

The chart is input to rendering; the cluster receives ordinary Kubernetes resources. Release history is managed by Helm and may contain sensitive rendered values, so protect access and do not template credentials into values.
