# Services: examples

## Example: If the Service exists but has no ready endpoints, check labels, namespace, Pod readiness, and named or numeric targetPort values.

A selector-based Service resolves matching Pods into EndpointSlices. ClusterIP is the usual in-cluster address; NodePort and LoadBalancer expose traffic through cluster and provider behavior.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `spec.type; spec.selector; spec.ports.port; targetPort; status`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `spec.type`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
