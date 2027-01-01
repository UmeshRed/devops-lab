# StatefulSets: real-world use

## Scenario

A Pod may remain Pending because its per-replica claim cannot provision or bind. Ordered rollout can wait on a Pod that never becomes Ready.

## Operational design

A StatefulSet assigns stable ordinals and identities. A governing headless Service supplies stable DNS; volumeClaimTemplates create claims for each replica. StatefulSet identity does not provide database replication or consistency.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
