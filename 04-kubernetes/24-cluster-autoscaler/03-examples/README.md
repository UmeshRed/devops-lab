# Cluster Autoscaler: examples

## Example: Adding nodes cannot fix a selector, taint, quota, topology, or storage constraint that the new nodes also fail. Read the scheduler’s exact reason first.

Cluster Autoscaler integrates with a supported cloud or infrastructure node group. It responds to unschedulable Pods and scale-down candidates, subject to constraints such as PDBs, local storage, affinity, and provider limits.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `node group min/max; scale-up; scale-down; expander; Pod scheduling constraints`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `node group min/max`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
