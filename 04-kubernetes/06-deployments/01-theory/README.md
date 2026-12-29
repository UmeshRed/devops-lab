# Deployment theory

## Desired state and reconciliation

A Deployment is an API object that records an application's Pod template and desired replica count. Kubernetes controllers repeatedly compare this desired state with actual state and take corrective action. This loop is called reconciliation.

Think of a hotel manager who wants twelve rooms staffed. If one employee is absent, the manager fills the gap. The request is a target that stays active, not a one-time instruction.

```mermaid
flowchart LR
  Desired[Deployment desired state] --> Controller[Deployment controller]
  Controller --> RS[ReplicaSet]
  RS --> Pods[Matching Pods]
  Pods --> Actual[Observed actual state]
  Actual --> Controller
```

## Deployment, ReplicaSet, and Pod

- **Deployment** owns rollout intent: which Pod template to run and how many replicas to keep.
- **ReplicaSet** maintains a count of Pods whose labels match its selector.
- **Pod** is the scheduled unit containing one or more containers.

When the Pod template changes, the Deployment creates a new ReplicaSet. During a rolling update, it increases the new ReplicaSet and decreases the old one according to the rollout strategy.

## Labels and selectors

The Deployment selector is how the controller identifies its Pods. Keep `spec.selector.matchLabels` and `spec.template.metadata.labels` aligned. Selectors on an `apps/v1` Deployment are immutable after creation; choose stable labels before rollout.

## Availability is layered

Three replicas only express a desired count. They do not guarantee three healthy copies, balanced placement, a working network path, or correct application behavior. Readiness probes, adequate capacity, failure-domain spreading, and service monitoring address different parts of availability.

## When to choose another controller

Use a Deployment for interchangeable replicas of a stateless application. A StatefulSet provides stable identity and ordered lifecycle, a DaemonSet targets eligible nodes, and a Job runs finite work to completion.
