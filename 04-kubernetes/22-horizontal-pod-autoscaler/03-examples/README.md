# Horizontal Pod Autoscaler: examples

## Example: Unknown metrics or missing requests can prevent a replica recommendation. If HPA owns replicas, avoid manually setting the workload’s replica field.

The HPA controller periodically calculates desired replicas from observed metrics and target values. Resource utilization depends on resource requests; custom metrics require a compatible metrics pipeline.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `scaleTargetRef; minReplicas; maxReplicas; metrics; behavior`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `scaleTargetRef`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
