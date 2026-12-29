# Deployment interview questions

Use the prompts first, then compare your answer with the key points. Strong answers explain what the controller observes and what evidence you would collect.

## Beginner

1. **What does a Deployment do?** It records a Pod template and desired replica count, then manages ReplicaSets to keep the workload near that state.
2. **What is a ReplicaSet?** A controller that maintains a requested count of Pods matching a label selector.
3. **Does `replicas: 3` mean three healthy Pods are guaranteed?** No. It is desired state; scheduling, startup, probes, and capacity determine observed availability.

## Intermediate

1. **What creates a new rollout revision?** A change to the Deployment's Pod template, such as the container image or Pod labels.
2. **Readiness versus liveness?** Readiness controls whether a Pod should receive traffic. Liveness tells Kubernetes whether to restart a stuck container.
3. **How do you debug Pods that stay Pending?** Inspect Pod events and compare resource requests and placement constraints with node capacity and namespace quota.

## Advanced

1. **How do `maxSurge` and `maxUnavailable` shape a rollout?** They bound temporary extra Pods and unavailable desired replicas. They trade rollout speed and capacity use against availability.
2. **Why can all Pods be Ready while users see errors?** The readiness endpoint can be too shallow, or failure may be outside the checked process. Compare probes with user-visible metrics and requests.
3. **Why are selectors important?** They define ownership and matching. A mismatch prevents the Deployment from managing its intended Pods; `apps/v1` selectors cannot later be changed.

## Expert and SRE scenario

**A new release is Ready but error rate rises. What do you do?** Check the service's error and latency signals, stop or reverse the rollout if impact is active, inspect the new ReplicaSet's logs and events, and verify the previous revision's behavior. Then determine why readiness passed, improve the signal, and check data compatibility before relying on rollback.

**A rollout stalls because surge Pods cannot schedule. What do you inspect?** ReplicaSet counts, Pod events, requests, node allocatable capacity, quotas, affinity, taints, and `maxSurge`/`maxUnavailable`. Restore safe capacity or adjust rollout parameters based on service tolerance, then watch the rollout and application metrics.
