# Troubleshooting: examples

## Example: A restart count is not a diagnosis. Previous logs, termination reason, events, probes, resource pressure, and recent rollout changes establish the cause.

Start with the user symptom, identify the affected object, inspect status and events, then follow its references to controllers and dependencies. Change one variable after forming a testable hypothesis.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `conditions; events; ownerReferences; EndpointSlices; containerStatuses; PVC status`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `conditions`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
