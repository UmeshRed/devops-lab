# StatefulSets: interview questions

## What problem does this resource solve?

Manage replicas with stable network identity and per-replica storage claims.

## How does Kubernetes implement the desired state?

A StatefulSet assigns stable ordinals and identities. A governing headless Service supplies stable DNS; volumeClaimTemplates create claims for each replica. StatefulSet identity does not provide database replication or consistency.

## Which fields and commands would you inspect first?

Start with `spec.serviceName; spec.replicas; spec.volumeClaimTemplates; podManagementPolicy; updateStrategy` and use: ` kubectl get statefulset,pods,pvc -n NAMESPACE; kubectl describe statefulset NAME; kubectl rollout status statefulset/NAME `

## What is a common failure mode?

A Pod may remain Pending because its per-replica claim cannot provision or bind. Ordered rollout can wait on a Pod that never becomes Ready.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
