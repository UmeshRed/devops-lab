# DaemonSets: examples

## Example: A missing Pod on a node may be caused by selectors, taints, resource pressure, or admission policy. Compare eligible nodes with actual DaemonSet Pods.

The DaemonSet controller creates a Pod for every node matching its placement rules. Node selectors, affinity, and tolerations affect eligibility; DaemonSets often need elevated access, so review their privileges closely.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `spec.template; nodeSelector; affinity; tolerations; updateStrategy`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `spec.template`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
