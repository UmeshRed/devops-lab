# Production Deployment operations

## Choose a rollout strategy

The default `RollingUpdate` strategy gradually replaces old Pods. `maxSurge` sets how many extra Pods may exist during an update; `maxUnavailable` sets how many desired Pods may be unavailable. For example:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1 # At most one extra Pod during this rollout.
    maxUnavailable: 0 # Keep all desired replicas available while updating.
```

This configuration needs spare cluster capacity for at least one surge Pod. If there is no headroom, a rollout can stall. With `maxUnavailable: 0`, availability is protected at the cost of requiring that extra capacity and potentially taking longer.

## Spread replicas

Use topology spread constraints or pod anti-affinity when replicas should be distributed across nodes or zones. Confirm the cluster has eligible nodes and the constraint matches the intended labels; strict placement can make Pods unschedulable.

## Capacity and scaling

Set CPU and memory requests from observed workload behavior. Limits can protect shared nodes, but an overly low CPU limit can throttle the application and a low memory limit can cause restarts. If using an HPA, define resource requests for the metrics it uses and understand how autoscaling changes replica targets.

## Security and supply chain

- Pin approved images by digest and record provenance.
- Scan images and update them through a controlled release process.
- Use non-root execution and a read-only root filesystem where compatible.
- Limit RBAC so only deployment automation and authorized operators can change the Pod template.
- Keep secrets out of image layers, plain manifests, and command history.

## Observe and recover

Track rollout duration, available replicas, restart rate, resource saturation, request errors, and latency. Keep logs and events available during the rollout. Roll back a bad template when safe, but first consider schema changes and external side effects that a rollback cannot undo.

## Alternatives and trade-offs

Deployments suit stateless replicas. StatefulSets suit stable identity and storage. DaemonSets suit node-level agents. Jobs suit finite work. A Deployment plus a Service supplies stable discovery and access, but production ingress, policy, and load balancing need separate configuration.
