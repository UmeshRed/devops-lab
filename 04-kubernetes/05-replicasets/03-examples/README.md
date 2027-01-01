# ReplicaSets: examples

## Example: Manually changing a Deployment-owned ReplicaSet is temporary because the Deployment may reconcile from its Pod template. Change the Deployment instead.

The ReplicaSet controller compares desired replicas with selected Pods and creates or deletes Pods to close the gap. A Deployment owns ReplicaSets during rollout and rollback.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `spec.replicas; spec.selector; spec.template; status.readyReplicas`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `spec.replicas`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
