# Kubernetes interview questions

## Beginner

1. **What is a Pod?** The scheduling unit containing one or more containers that share network identity and may share volumes.
2. **What does a Service provide?** A stable endpoint and discovery for selected backends.

## Intermediate

1. **Deployment versus ReplicaSet?** A Deployment manages ReplicaSets to control revisions and rollouts; a ReplicaSet maintains matching Pod count.
2. **ConfigMap versus Secret?** Both supply configuration, but Secret is intended for sensitive data and still requires encryption and access controls.

## Advanced

1. **Why can a Deployment have desired replicas but low availability?** Scheduling, image pulls, probes, quota, or application startup can block readiness.
2. **Why can a Service have no endpoints?** Selectors mismatch or matching Pods are absent/not ready.

## SRE scenario

**A release is Ready but latency rises. What do you do?** Check user impact and version-specific latency, inspect traces and resource saturation, choose rollback if safe, verify recovery, and determine why readiness or pre-release signals missed the regression. Discuss data-migration compatibility before rollback.
