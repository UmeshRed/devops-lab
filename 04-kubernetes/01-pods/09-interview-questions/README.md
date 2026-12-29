# Pod interview questions

## Beginner

1. **What is a Pod?** The smallest unit Kubernetes schedules; it groups one or more containers with shared network identity and shared volume mounts.
2. **Do Pods run across multiple nodes?** No. Containers in a Pod run together on one node.
3. **Does a Running Pod mean the app is healthy?** No. Running is a Pod phase; readiness and application-level checks answer other questions.

## Intermediate

1. **How do containers in one Pod communicate?** They can use `localhost` and share the Pod network namespace, including one port space.
2. **What is the difference between Pod restart policy and a Deployment?** Restart policy restarts containers inside a Pod. A Deployment manages ReplicaSets and replacement Pod objects.
3. **What does Pending mean?** The Pod is accepted but is not fully running; it may be unscheduled, pulling an image, mounting a volume, or doing setup.

## Advanced

1. **Why is one application container per Pod common?** It keeps scaling, health, and rollout boundaries clear while still allowing tightly coupled sidecars when necessary.
2. **How is Pod phase different from container state?** Pod phase summarizes the Pod. A container independently reports Waiting, Running, or Terminated.
3. **Why can `kubectl get pod` show `Running` and `0/1` Ready?** The main process started, but the readiness probe or another Pod readiness condition has not passed.

## Expert and SRE scenarios

1. **A Pod is Pending during a rollout. What do you inspect?** Pod conditions and events, resource requests, node allocatable capacity, selectors, affinity, taints, quota, and volume attachment.
2. **A Pod vanished after a node outage and did not return. Why?** A standalone Pod has no controller to create a replacement. Use a Deployment or another suitable workload controller for managed workloads.
3. **The container restarts during an outage. What evidence distinguishes app failure from a bad liveness probe?** Termination reason and exit code, current and previous logs, probe events and thresholds, resource saturation, and dependency health. Avoid increasing probe failure thresholds without identifying why it fails.
