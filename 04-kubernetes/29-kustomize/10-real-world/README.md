# Kustomize: real-world use

## Scenario

A patch may alter selectors, container lists, or namespaces unexpectedly. Inspect rendered output and diff the target before applying.

## Operational design

A base describes common resources; overlays add environment-specific changes. Kustomize renders the final YAML before kubectl applies it, making rendered output review essential.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
