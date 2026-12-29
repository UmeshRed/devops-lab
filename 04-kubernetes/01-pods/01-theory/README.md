# Pod theory

## What a Pod represents

A Pod is a group of one or more containers that Kubernetes schedules as a unit. Its containers share a network namespace, IP address, port space, and any volumes mounted by the Pod. They may communicate over `localhost`; because they share ports, two containers cannot both bind the same port in that Pod.

Pod containers are co-located on one node. A Pod does not span nodes. This makes the shared lifecycle useful for tightly coupled helpers, but it also means every additional container increases the Pod's resource and operational footprint.

## Why Kubernetes has Pods

Kubernetes needs a unit that combines containers with shared networking, storage mounts, security context, restart policy, and scheduling requirements. A Pod provides that unit. The container remains the packaging and process boundary; the Pod adds the Kubernetes runtime context around it.

## Desired state and observed status

The Pod `spec` says what should run. The `status` reports what Kubernetes observes. Controllers and kubelets reconcile toward the specification, but they cannot promise an application is useful merely because the container process started.

### Pod phases

| Phase | Meaning |
| --- | --- |
| `Pending` | Accepted but not fully running; scheduling, setup, or image pull may still be underway. |
| `Running` | Bound to a node and at least one primary container has started. |
| `Succeeded` | All containers terminated successfully and will not be restarted. |
| `Failed` | All containers terminated and at least one failed, or the Pod ended in failure. |
| `Unknown` | Kubernetes cannot determine the Pod state, commonly because node communication is unavailable. |

Phases are broad summaries. Container states are `Waiting`, `Running`, and `Terminated`. Conditions such as `PodScheduled`, `Initialized`, `ContainersReady`, and `Ready` give additional detail.

## Scheduling and node binding

The scheduler chooses a node based on requests, available capacity, selectors, affinity, taints and tolerations, and other constraints. The Pod is bound once. If that node fails, a higher-level controller can create a different Pod on another node; Kubernetes does not move the original Pod object to a new node.

## Restart policy

For regular Pods, `Always` is the default. `OnFailure` restarts a container after a non-zero exit; `Never` does not restart it. These settings describe container restart behavior inside the Pod. They do not make a standalone Pod object self-healing after deletion or node loss.

Workload controllers normally use `Always`. Jobs use `OnFailure` or `Never` because their containers are expected to complete. Avoid changing restart policy casually on a long-running service.

## Probes answer different questions

- **Startup**: has a slow-starting app completed its startup phase?
- **Readiness**: should this Pod receive traffic right now?
- **Liveness**: is the process stuck badly enough that restarting it may help?

A failed readiness probe removes the Pod from ready endpoints; a failed liveness probe restarts the container. A liveness probe should not fail merely because a downstream service is temporarily unavailable.
