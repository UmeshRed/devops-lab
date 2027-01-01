# Service Mesh: examples

## Example: Retries can amplify an outage and mesh failure can affect every request. Bound retries and timeouts and test control-plane or data-plane failure modes.

A mesh typically combines workload identity, traffic policy, encryption, and telemetry through proxies or node-level data-plane components. It adds dependencies and can change retries, timeouts, and failure behavior.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `identity; mTLS; traffic policy; gateways; telemetry; control-plane health`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `identity`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
