# Secrets: real-world use

## Scenario

A Secret manifest in Git is readable by repository users even when its data is base64. Do not print decoded values; restrict mounts and RBAC.

## Operational design

Secret data is base64-encoded by the API representation; encoding is not confidentiality. Access depends on RBAC, etcd encryption configuration, node and process security, and which containers receive the value.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
