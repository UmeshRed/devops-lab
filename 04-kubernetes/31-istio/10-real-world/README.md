# Istio: real-world use

## Scenario

A valid custom resource may still target the wrong host, subset, gateway, or namespace. Check analysis output and proxy config against the installed version and mode.

## Operational design

Istio behavior depends on deployment mode and release. Sidecar and ambient modes have different data paths. Istio custom resources are reconciled by Istio components and must match installed CRDs.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
