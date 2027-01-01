# Ingress: examples

## Example: Creating an Ingress without a controller does not expose a route. A route with no endpoints often points to a Service selector or readiness issue.

An Ingress object describes host and path routing. A controller must implement the rules and provide an address. DNS, TLS, class selection, backend Service, and controller behavior all matter. For new advanced traffic features, evaluate Gateway API.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `spec.ingressClassName; rules; pathType; backend.service; tls`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `spec.ingressClassName`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
