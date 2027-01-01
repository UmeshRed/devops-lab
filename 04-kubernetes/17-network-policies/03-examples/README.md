# Network Policies: examples

## Example: A policy object can be accepted without being enforced by the CNI. Test a permitted and denied flow from real Pods and verify DNS egress if required.

Policies select Pods and add allowed traffic rules. Once a direction is isolated, traffic is limited to the union of matching allow rules. Enforcement and supported behavior depend on the CNI implementation.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `podSelector; policyTypes; ingress.from; egress.to; ports`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `podSelector`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
