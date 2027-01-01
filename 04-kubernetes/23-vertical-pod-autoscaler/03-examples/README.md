# Vertical Pod Autoscaler: examples

## Example: A missing VPA CRD or controller means no recommendation is produced. Check installation and conditions before changing workload requests.

VPA needs its recommender and admission/update components installed. Modes determine whether it only recommends or changes requests, sometimes by recreating Pods. Compatibility with HPA and workload disruption must be evaluated.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `targetRef; updatePolicy.updateMode; resourcePolicy; status.recommendation`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `targetRef`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
