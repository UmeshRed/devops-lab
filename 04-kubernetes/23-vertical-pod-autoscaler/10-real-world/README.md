# Vertical Pod Autoscaler: real-world use

## Scenario

A missing VPA CRD or controller means no recommendation is produced. Check installation and conditions before changing workload requests.

## Operational design

VPA needs its recommender and admission/update components installed. Modes determine whether it only recommends or changes requests, sometimes by recreating Pods. Compatibility with HPA and workload disruption must be evaluated.

Before adopting this pattern, define the workload owner, failure signal, capacity expectation, and recovery action. Confirm which cluster add-on or external service implements any behavior not guaranteed by the Kubernetes API.

## Review questions

- Which object is authoritative, and who changes it?
- What happens during node, dependency, or controller failure?
- What evidence should the on-call engineer inspect?
- What is the cleanup, rollback, or data recovery path?
