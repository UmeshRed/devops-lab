# ReplicaSets

## What a ReplicaSet does

A ReplicaSet keeps a desired number of matching Pods running. It compares its `spec.replicas` target with the Pods selected by its labels, then creates or deletes Pods to reduce the difference. This is a reconciliation loop, not a one-time launch command.

## Explain it simply

A theater manager needs six ushers on duty. If one leaves, the manager finds a replacement. A ReplicaSet follows the same count-based idea for Pods.

```mermaid
flowchart TD
  Spec[ReplicaSet: replicas=3] --> Controller[ReplicaSet controller]
  Controller --> P1[Matching Pod]
  Controller --> P2[Matching Pod]
  Controller --> P3[Matching Pod]
  Missing[One Pod deleted] --> Controller
  Controller --> Replacement[Replacement Pod]
```

## Manifest example

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web-rs
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:1.31.11-alpine
          ports:
            - name: http
              containerPort: 80
```

The selector must match the Pod template labels. If a matching Pod already exists, the ReplicaSet may adopt it, so selectors must be chosen carefully. A direct ReplicaSet does not manage revisions or rolling updates.

## Hands-on lab

Save the example as `replicaset.yaml`, then run:

```bash
kubectl apply -f replicaset.yaml
kubectl get replicaset web-rs
kubectl get pods -l app=web
kubectl scale replicaset/web-rs --replicas=2
kubectl get replicaset web-rs
kubectl delete -f replicaset.yaml
```

Expected: three matching Pods first, then two after scaling. Deleting the ReplicaSet also removes Pods it owns. Do not run this label selector in a namespace where unrelated `app=web` Pods exist.

## Common errors

- **Zero Pods created:** the template labels do not match the selector or the ReplicaSet cannot schedule Pods.
- **Unexpected Pod adoption:** the selector matched an existing Pod.
- **Pods remain Pending:** requests, quota, taints, affinity, or storage prevent scheduling.
- **Pods return after manual deletion:** that is expected; the ReplicaSet is restoring the requested count.

Use `kubectl describe rs web-rs`, inspect events, and compare selector and template labels.

## ReplicaSet versus Deployment

In most application cases, create a Deployment, not a ReplicaSet directly. A Deployment manages ReplicaSets to provide rollout history and controlled updates. ReplicaSets are still useful to understand because they do the actual replica-count reconciliation underneath a Deployment.

## Production guidance

Keep selectors specific and stable. Size replicas with capacity and failure domains in mind. A count of three on one node does not protect against that node failing. Monitor desired, ready, and available counts, and use a Deployment for controlled application releases.

## Interview questions

1. What happens when a selected Pod is deleted? The ReplicaSet creates a replacement.
2. Does a ReplicaSet perform rolling updates? Not by itself; a Deployment manages revision changes through ReplicaSets.
3. Why must selector and template labels match? They define which Pods the ReplicaSet owns and creates.

## References

- [ReplicaSet concept](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

## Numbered learning sections

| Section |
| --- |
| [Theory](01-theory/README.md) |
| [Labs](02-labs/README.md) |
| [Examples](03-examples/README.md) |
| [YAML](04-yaml/README.md) |
| [Commands](05-commands/README.md) |
| [Cheat sheets](06-cheatsheets/README.md) |
| [Common errors](07-common-errors/README.md) |
| [Troubleshooting](08-troubleshooting/README.md) |
| [Interview questions](09-interview-questions/README.md) |
| [Real-world](10-real-world/README.md) |
| [Best practices](11-best-practices/README.md) |
| [Production](12-production/README.md) |
| [Diagrams](13-diagrams/README.md) |
| [References](14-references/README.md) |
