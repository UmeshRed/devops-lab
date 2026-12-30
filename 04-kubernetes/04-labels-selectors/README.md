# Labels and selectors

## The problem they solve

Labels attach small key-value facts to Kubernetes objects. Selectors find objects whose labels match a query. Controllers and Services use selectors to identify the Pods they manage or serve. Labels are not unique IDs; several objects can share the same labels.

## Explain it simply

Labels are sticky notes on boxes: `app=store`, `tier=api`, `env=dev`. A selector is the rule on a shelf telling you which boxes belong there. If the note and rule disagree, the box is not found.

```mermaid
flowchart LR
  P1[Pod app=store tier=api] --> S[Selector app=store]
  P2[Pod app=store tier=worker] --> S
  P3[Pod app=other tier=api] -. does not match .-> S
```

## Equality and set-based selection

Equality selectors use `key=value` or `key!=value`. Set-based selectors can express `in`, `notin`, and `exists`, such as `environment in (dev,stage)`. Commas between selector requirements mean AND. There is no general OR operator across different keys in one selector.

Labels should describe identity and grouping, such as application, component, environment, or release track. Put longer descriptions and ownership notes in annotations instead. Avoid high-cardinality values such as request IDs as labels; they create too many metric or query series.

## Hands-on lab

Save this as `label-demo.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: label-demo
  labels:
    app: catalog
    tier: api
    environment: dev
spec:
  containers:
    - name: web
      image: nginx:1.31.11-alpine
```

Run:

```bash
kubectl apply -f label-demo.yaml
kubectl get pods -l 'app=catalog,tier in (api,worker)'
kubectl get pod label-demo --show-labels
kubectl delete -f label-demo.yaml
```

Expected: the first query returns `label-demo` because both selector requirements match. The second displays its labels. The delete removes the standalone Pod. Run only in a development namespace.

## Common errors

- **Service has no endpoints:** its selector keys or values do not match the Pod labels.
- **Deployment manages unexpected Pods:** the selector is too broad and matches another workload's labels.
- **Pod does not appear in `kubectl get -l`:** check spelling, case, namespace, and selector syntax.

Debug with `kubectl get pods --show-labels`, `kubectl describe service <name>`, and `kubectl get endpointslices`.

## Production guidance

Use consistent, documented label keys. Make controller selectors narrow and stable; Deployment selectors are immutable after creation. Use standard Kubernetes recommended labels where useful. Labels route traffic and ownership, so accidental changes can alter Service membership or controller scope.

## Interview questions

1. What is the difference between labels and annotations? Labels are queryable selectors; annotations store non-identifying metadata.
2. How does `app=api,env=prod` behave? Both requirements must match.
3. Why avoid request IDs in labels? They cause unbounded cardinality in queries and metrics.

## References

- [Labels and selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
- [Recommended labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/)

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
