# StatefulSets

StatefulSets manage Pods that need stable identities, ordered lifecycle behavior, and often one persistent claim per replica. They are useful for clustered systems whose members cannot be treated as interchangeable.

## Learning goals

- Explain the resource lifecycle and how Kubernetes reports its state.
- Write and review a minimal manifest for the common use case.
- Diagnose a failure using status, events, and related resources.
- Identify the security, reliability, or operational trade-off before using it in production.

## How it works

Kubernetes accepts the desired configuration through the API server. A controller or other component observes that configuration, performs work, and updates status. The controller may retry when dependencies are unavailable, so the application and its operations should account for delayed or repeated actions.

The central fields to recognize are `serviceName; volumeClaimTemplates; podManagementPolicy; updateStrategy`. Start with these fields, then inspect the API reference for optional settings supported by the cluster version.

## First investigation

```sh
kubectl get statefulset,pods,pvc; kubectl describe statefulset NAME; kubectl rollout status statefulset/NAME
```

Record the namespace, current object status, recent events, and any dependent resources before changing anything.

## Minimal workflow

1. Choose a disposable namespace and verify the active context.
2. Apply a small manifest with explicit names, labels, and resource references.
3. Wait for the controller to reconcile and inspect status and events.
4. Test the intended behavior from the workload or client that depends on it.
5. Change one field, observe the difference, and clean up the lab resources.

## Failure cases to practice

StatefulSet ordinals and persistent claims preserve identity, not application consistency. Follow the database or cluster software’s own replication and recovery procedures.

Also test an invalid reference or selector in a disposable environment. Find the error in the object status or event stream, fix the input, and confirm that reconciliation recovers.

## Review checklist

- Is the target namespace and context correct?
- Are labels, selectors, names, and references consistent?
- Does the workload have the permissions and resources it needs?
- Can the operation be retried safely?
- What status, metric, event, or log proves it is healthy?
- What is the rollback or data recovery path?

## Further reading

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)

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
