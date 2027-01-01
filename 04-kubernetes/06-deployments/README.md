# Deployments

A Kubernetes Deployment keeps an application running as a chosen number of interchangeable Pods. It also manages gradual changes to the Pod template, such as releasing a new container image and rolling back a bad release.

## Lesson map

This topic is organized into theory, a lab, examples, YAML, commands, cheat sheet, common errors, troubleshooting, interview questions, real-world use, best practices, production operations, diagrams, and references. Start with [theory](01-theory/README.md), then run the [lab](02-labs/README.md).

| Section | What you will learn |
| --- | --- |
| [Theory](01-theory/README.md) | Desired state, reconciliation, ReplicaSets, and rollout behavior. |
| [Labs](02-labs/README.md) | Create, inspect, scale, update, roll back, and clean up a Deployment. |
| [Examples](03-examples/README.md) | Common declarative and imperative ways to make changes. |
| [YAML](04-yaml/README.md) | Read the Deployment manifest field by field. |
| [Commands](05-commands/README.md) | Inspect and operate Deployments with `kubectl`. |
| [Cheat sheets](06-cheatsheets/README.md) | A short release and recovery reminder. |
| [Common errors](07-common-errors/README.md) | Match symptoms to causes and first fixes. |
| [Troubleshooting](08-troubleshooting/README.md) | Follow a consistent incident investigation sequence. |
| [Interview questions](09-interview-questions/README.md) | Practice from fundamentals through SRE scenarios. |
| [Real-world use](10-real-world/README.md) | See why replicated, replaceable application instances matter. |
| [Best practices](11-best-practices/README.md) | Make workload changes safer and easier to operate. |
| [Production](12-production/README.md) | Plan capacity, rollout strategy, observability, and recovery. |
| [Diagrams](13-diagrams/README.md) | Trace reconciliation and a rolling update visually. |
| [References](14-references/README.md) | Read the upstream Kubernetes and image documentation. |

## The problem a Deployment solves

A Pod is replaceable. If you create one Pod directly and it stops, Kubernetes does not know that you wanted another one. If you create many Pods by hand, you must keep the count and versions consistent yourself.

A Deployment records the desired state and gives Kubernetes a controller to maintain it. You describe the application once; the controller keeps reconciling the cluster toward that description.

## Explain it simply

Imagine a restaurant manager who needs three cooks on every shift. The manager tracks the count and arranges a replacement when a cook calls in sick. When the menu changes, the manager introduces the new recipe gradually and can return to the previous recipe if customers report a problem.

The Deployment is the staffing plan. Its ReplicaSet tracks the number of cooks. The Pods are the actual cooks doing the work.

## Architecture

```mermaid
flowchart TD
    Manifest[Deployment manifest: 3 replicas, image version] --> API[Kubernetes API server]
    API --> Controller[Deployment controller]
    Controller --> NewRS[New ReplicaSet]
    NewRS --> PodA[New Pod 1]
    NewRS --> PodB[New Pod 2]
    NewRS --> PodC[New Pod 3]
    Controller -. scales old version down during rollout .-> OldRS[Previous ReplicaSet]
```

### Components

| Component | Job |
| --- | --- |
| Deployment | Stores the desired replica count and Pod template; manages rollout history. |
| ReplicaSet | Creates or removes Pods until its matching count equals the requested count. |
| Pod template | Describes the labels, containers, probes, resources, and other Pod settings. |
| Controller | Watches actual state and makes changes until it matches the desired state. |

### What happens when you apply a Deployment

1. `kubectl` sends the manifest to the Kubernetes API server.
2. The API server validates and stores the desired state.
3. The Deployment controller creates or updates a ReplicaSet for the Pod template.
4. The ReplicaSet creates Pods; the scheduler assigns them to eligible nodes.
5. Kubelets start the containers and report their status.
6. Readiness probes tell Kubernetes when a Pod can receive traffic.
7. The Deployment reports rollout progress and whether the requested replicas are available.

```text
You apply a change
        ↓
API server stores desired state
        ↓
Deployment creates or updates a ReplicaSet
        ↓
ReplicaSet brings Pods up or down
        ↓
Readiness succeeds
        ↓
Rollout becomes available
```

## A minimal Deployment

Save this as `deployment.yaml`:

```yaml
apiVersion: apps/v1 # Use the stable API group for Deployments.
kind: Deployment # Ask Kubernetes to manage a replicated application.
metadata:
  name: web # Name of this Deployment.
  labels:
    app: web # Label used to identify this application.
spec:
  replicas: 3 # Keep three matching Pods running.
  revisionHistoryLimit: 5 # Retain recent ReplicaSets for rollback.
  selector:
    matchLabels:
      app: web # The Deployment manages Pods with this label.
  template: # Blueprint used whenever a Pod is created.
    metadata:
      labels:
        app: web # Must match spec.selector.matchLabels above.
    spec:
      containers:
        - name: web # Container name inside each Pod.
          image: nginx:1.31.11-alpine # Versioned image for this learning example.
          imagePullPolicy: IfNotPresent # Reuse a node's cached image when available.
          ports:
            - name: http # Give the port a stable name for probes and Services.
              containerPort: 80 # The container listens for HTTP on port 80.
          readinessProbe:
            httpGet:
              path: / # A successful HTTP response means the app can serve requests.
              port: http # Use the named port above.
            periodSeconds: 5 # Repeat the readiness check every five seconds.
          resources:
            requests:
              cpu: 50m # Reserve 0.05 CPU core for scheduling this container.
              memory: 64Mi # Reserve 64 MiB of memory for scheduling.
            limits:
              cpu: 250m # Allow bursts up to 0.25 CPU core.
              memory: 128Mi # Restart the container if it exceeds this memory limit.
```

`spec.selector.matchLabels` must match `spec.template.metadata.labels`. The selector tells the Deployment which Pods it owns. Kubernetes rejects a Deployment whose selector does not match its Pod template.

The `replicas` value is a target, not a one-time command. If a Pod is deleted, the ReplicaSet creates another. `readinessProbe` controls whether a Pod is considered ready for traffic; a running container is not automatically a ready application.

The resource requests are used for scheduling. Limits cap container use. The values above are small teaching defaults; measure your workload and check cluster capacity before choosing production values.

## Hands-on lab: create, inspect, scale, and roll back

### Prerequisites

- A working Kubernetes cluster, such as kind, minikube, or a development cluster.
- `kubectl` configured for that cluster.
- Permission to create Deployments and Pods in your current namespace.
- Enough node capacity for three small NGINX containers.

Check your context before applying anything:

```bash
kubectl config current-context
kubectl get nodes
```

The first command prints the selected cluster context. The second should list at least one node with `Ready` status.

### 1. Apply the manifest

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/web --timeout=120s
kubectl get deployment web
kubectl get pods -l app=web
```

`apply` creates or updates the declared resource. `rollout status` waits for the new revision to become available. `-l app=web` filters Pods by label.

Expected Deployment columns after the rollout:

```text
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web    3/3     3            3           ...
```

The age varies. The important result is that `READY`, `UP-TO-DATE`, and `AVAILABLE` each show three.

### 2. Reach the application locally

In one terminal, forward local port 8080 to port 80 on a Deployment Pod:

```bash
kubectl port-forward deployment/web 8080:80
```

In another terminal, request the page:

```bash
curl -I http://127.0.0.1:8080/
```

Expected response begins with an HTTP success status such as `HTTP/1.1 200 OK`. Stop the port-forward with `Ctrl+C` when finished. A port-forward is for local inspection; it is not a production ingress path.

### 3. Scale to four replicas

```bash
kubectl scale deployment/web --replicas=4
kubectl rollout status deployment/web --timeout=120s
kubectl get deployment web
```

Expected `READY` and `AVAILABLE` values are `4/4` and `4`. Scaling changes the desired count stored on the Deployment. For a lasting environment, update the manifest too, or the next apply will restore the manifest's count of three.

### 4. Roll out a new image and undo it

Update the image to the slim variant of the same version:

```bash
kubectl set image deployment/web web=nginx:1.31.11-alpine-slim
kubectl rollout status deployment/web --timeout=120s
kubectl rollout history deployment/web
```

`set image` edits the Pod template, which creates a new Deployment revision. A rollout can be reversed with:

```bash
kubectl rollout undo deployment/web
kubectl rollout status deployment/web --timeout=120s
kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

The last command should print `nginx:1.31.11-alpine` after rollback. In real delivery pipelines, update the version-controlled manifest as part of the release so Git and the cluster describe the same desired state.

### Cleanup

```bash
kubectl delete -f deployment.yaml
```

This removes the Deployment and the ReplicaSets and Pods it manages. If you scaled it during the lab, deleting the manifest still removes the Deployment by name and its owned resources.

## Useful commands

| Command | What it tells or changes |
| --- | --- |
| `kubectl get deployments` | Lists Deployments in the current namespace. |
| `kubectl describe deployment web` | Shows the Deployment spec, status, and recent events. |
| `kubectl get replicasets -l app=web` | Shows ReplicaSets created for this application. |
| `kubectl get pods -l app=web -o wide` | Shows matching Pods and their assigned nodes. |
| `kubectl rollout status deployment/web` | Watches the current rollout until it succeeds or stalls. |
| `kubectl rollout history deployment/web` | Lists recorded Deployment revisions. |
| `kubectl rollout undo deployment/web` | Returns to the previous revision. |
| `kubectl scale deployment/web --replicas=4` | Changes the desired replica count immediately. |
| `kubectl logs deployment/web` | Reads logs from a Pod selected by the Deployment. |
| `kubectl get events --sort-by=.metadata.creationTimestamp` | Shows recent cluster events, often useful when progress stalls. |

## Common errors and troubleshooting

| Symptom | Likely cause | Debug and fix |
| --- | --- | --- |
| Deployment shows `0/3` ready and Pods say `ImagePullBackOff` | Image name or tag is unavailable, or the registry needs credentials. | Run `kubectl describe pod <pod-name>` and inspect Events. Correct the image reference or configure an `imagePullSecret` for a private registry. |
| Pods stay `Pending` | No node has enough requested resources, or a scheduling rule cannot be satisfied. | Run `kubectl describe pod <pod-name>` and check Events. Review requests, node capacity, taints, affinity, and quotas. |
| Deployment never becomes available | The container exits, the readiness check fails, or policy blocks the Pod. | Run `kubectl describe deployment web`, `kubectl describe pod <pod-name>`, and `kubectl logs <pod-name> --previous`. Fix the cause shown in events or logs, then wait for the new rollout. |
| `kubectl apply` says selector does not match template labels | `spec.selector.matchLabels` and `spec.template.metadata.labels` differ. | Make the labels identical. Deployment selectors are immutable after creation, so a broken existing Deployment may need a planned delete and recreate. |
| A bad version is still receiving traffic | The new Pods became ready even though the application behavior is wrong. | Roll back with `kubectl rollout undo deployment/web`, then verify application behavior and logs. A readiness probe checks availability, not business correctness. |
| `kubectl rollout status` times out | Pods are not becoming ready before the client timeout. | Inspect `kubectl get pods`, `kubectl describe deployment web`, and namespace events. The client timeout does not itself cancel the rollout. |

### A repeatable debugging sequence

1. Check the Deployment and Pod counts: `kubectl get deployment web` and `kubectl get pods -l app=web`.
2. Read the Deployment conditions and events: `kubectl describe deployment web`.
3. Inspect a failing Pod: `kubectl describe pod <pod-name>`.
4. Read current or previous container logs: `kubectl logs <pod-name>` or `kubectl logs <pod-name> --previous`.
5. Fix the manifest or application, apply the change, and wait for rollout status again.

## Production guidance

### Why teams use Deployments

Deployments fit stateless services where replicas can be replaced independently. They provide a declarative replica count, self-healing through ReplicaSets, controlled rollouts, and revision history. A Deployment does not make an application highly available by itself: the app needs suitable replicas, capacity, health checks, networking, and failure-domain placement.

### Rollout strategy and capacity

The default rolling update strategy gradually creates new Pods and removes old ones. `maxSurge` controls extra Pods allowed during a rollout; `maxUnavailable` controls how many desired Pods may be unavailable. Tune them with the application's capacity, startup time, and cluster headroom in mind. A surge value that cannot fit on any node can leave a rollout waiting indefinitely.

For critical applications, use multiple replicas and spread them across nodes or zones with topology spread constraints or pod anti-affinity. A replica count of three on one node does not survive that node's failure.

### Health checks

- **Readiness**: should this Pod receive traffic right now?
- **Liveness**: is the process stuck and should Kubernetes restart it?
- **Startup**: does this slow-starting app need extra time before liveness checks begin?

Use an endpoint that reflects the actual purpose of each check. A liveness probe that fails during a temporary dependency outage can cause restart loops. A readiness check that only returns success while the process exists may send traffic to an unusable app.

### Security

- Pin production images to an approved immutable digest and scan them in the release pipeline.
- Run containers with the least privilege they support; set a non-root user, read-only filesystem, and dropped Linux capabilities where the image allows it.
- Apply Pod Security standards, least-privilege RBAC, and network policies appropriate to the workload.
- Do not put credentials in a Deployment manifest or ConfigMap. Use a secret-management workflow suitable for the cluster.
- Keep Kubernetes and base images patched, and control who can update workload templates.

The NGINX image in this beginner lab is chosen for a small, visible HTTP response. Before using an image or security setting in production, verify its runtime behavior and support model.

### Observability and recovery

Alert on availability and user-visible service health, not only Pod count. Monitor rollout duration, restart count, resource saturation, request errors, and latency. Keep deployment events and application logs available during incidents. Use version control and a release record to identify the last known good image and manifest.

Rollback restores a previous Pod template; it does not undo database migrations, external side effects, or incompatible data changes. Design schema changes so old and new application versions can overlap safely during a rollout.

### When a Deployment is not the right controller

| Workload need | Consider |
| --- | --- |
| Stable network identity and ordered storage for a database cluster | StatefulSet |
| One Pod on every eligible node | DaemonSet |
| A finite task that runs to completion | Job |
| A recurring scheduled task | CronJob |

## Interview questions

### Beginner

1. What problem does a Deployment solve that a bare Pod does not?
2. What is the relationship between a Deployment, ReplicaSet, and Pod?
3. What does the `replicas` field mean?

### Intermediate

1. What changes create a new Deployment revision?
2. How do readiness and liveness probes differ?
3. How would you investigate a rollout stuck with Pods in `Pending`?

### Advanced

1. How do `maxSurge` and `maxUnavailable` affect rollout capacity and availability?
2. Why can a readiness probe pass while users still experience a broken release?
3. What happens if the Pod template labels do not match the Deployment selector?

### Expert and SRE scenarios

1. A rollout created new Pods, but error rates rose while all replicas show ready. How do you reduce impact, roll back, and establish why the probe missed the failure?
2. A Deployment rollout stalls because surge Pods cannot schedule. What cluster and workload signals do you inspect, and how do you restore safe progress?
3. A previous application version is incompatible with a completed database migration. Why is Deployment rollback insufficient, and how would you design the release to support recovery?

## Summary

A Deployment stores the desired replica count and Pod template. It manages ReplicaSets, which keep the matching Pod count at the requested level. Readiness checks, rollout status, revision history, and rollback help teams release changes safely, but they do not replace application-level monitoring, capacity planning, or compatible data migrations.

## References

- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes Deployment task guide](https://kubernetes.io/docs/tasks/run-application/run-stateless-application-deployment/)
- [Kubernetes probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [NGINX official image tags](https://hub.docker.com/_/nginx/tags)

## Numbered learning sections

| Section |
| --- |
| [Theory](01-theory/README.md) |
| [Labs](02-labs/README.md) |
| [Examples](03-examples/README.md) |
| [YAML](04-yaml/README.md) |
| [Commands](05-commands/README.md) |
| [Cheat sheets](06-cheatsheets/README.md) |
| [Common errors](07-common-errors/README.md) |
| [Troubleshooting](08-troubleshooting/README.md) |
| [Interview questions](09-interview-questions/README.md) |
| [Real-world](10-real-world/README.md) |
| [Best practices](11-best-practices/README.md) |
| [Production](12-production/README.md) |
| [Diagrams](13-diagrams/README.md) |
| [References](14-references/README.md) |
