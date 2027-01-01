# Ingress: real-world use

## Scenario

Creating an Ingress without a controller does not expose a route. A route with no endpoints often points to a Service selector or readiness issue.

## Operational design

An Ingress object describes host and path routing. A controller must implement the rules and provide an address. DNS, TLS, class selection, backend Service, and controller behavior all matter. For new advanced traffic features, evaluate Gateway API.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
