# Services: real-world use

## Scenario

If the Service exists but has no ready endpoints, check labels, namespace, Pod readiness, and named or numeric targetPort values.

## Operational design

A selector-based Service resolves matching Pods into EndpointSlices. ClusterIP is the usual in-cluster address; NodePort and LoadBalancer expose traffic through cluster and provider behavior.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
