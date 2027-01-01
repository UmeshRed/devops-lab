# Multi-container Pods

## Lesson map

| Section | Focus |
| --- | --- |
| [Theory](01-theory/README.md) | Pod sharing, coupling, and sidecar lifecycle. |
| [Labs](02-labs/README.md) | Run and inspect a web container with a file-writing sidecar. |
| [Examples](03-examples/README.md) | Sidecars, adapters, and when to split workloads. |
| [YAML](04-yaml/README.md) | Read the shared-volume manifest field by field. |
| [Commands](05-commands/README.md) | Select the correct container for logs and exec. |
| [Cheat sheets](06-cheatsheets/README.md) | Keep a safe build-inspect-cleanup sequence nearby. |
| [Common errors](07-common-errors/README.md) | Diagnose readiness, shared files, and container failures. |
| [Troubleshooting](08-troubleshooting/README.md) | Follow evidence across each container and shared resource. |
| [Interview questions](09-interview-questions/README.md) | Practice design and incident questions. |
| [Real-world use](10-real-world/README.md) | Understand when co-located helpers are valuable. |
| [Best practices](11-best-practices/README.md) | Keep sidecars narrow and predictable. |
| [Production](12-production/README.md) | Plan resource, security, probe, and shutdown behavior. |
| [Diagrams](13-diagrams/README.md) | Visualize shared networking and files. |
| [References](14-references/README.md) | Read the upstream Pod and sidecar documentation. |

## What problem do they solve?

Some containers are helpers for one application and need to share its lifecycle, network identity, or files. A multi-container Pod schedules those tightly coupled containers together. Kubernetes still treats the Pod as one unit: it is placed on one node, has one Pod IP, and its containers start and stop as part of the same Pod lifecycle.

Use one main container per Pod as the default. Add a sidecar only when it needs close coupling, such as a local proxy or a helper that prepares files through a shared volume. If two services need independent scaling, release cadence, or failure boundaries, give them separate Pods and connect them with a Service.

## Explain it simply

Think of a food truck. The cook and cashier work in one truck, share the same address and supplies, and move together. A sidecar is a helper in the same truck. Two unrelated shops should not be forced into one truck.

```mermaid
flowchart LR
  subgraph Pod[One Pod on one node]
    App[Application container] -->|localhost| Helper[Proxy or helper]
    App <-->|shared mount| Volume[(emptyDir or other volume)]
    Helper <-->|shared mount| Volume
  end
  Service[Service] --> Pod
```

Containers share the Pod network namespace and can connect through `localhost`. They do not automatically share a filesystem; both must mount the same Pod volume. Because ports are shared, containers in one Pod must not bind the same port.

## Example: a file-producing sidecar

The following Pod has NGINX serve a shared directory while a BusyBox helper refreshes `index.html`. The application container owns HTTP traffic; the sidecar writes content into the shared `emptyDir`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-writer
  labels:
    app: web-with-writer
spec:
  containers:
    - name: web
      image: nginx:1.31.11-alpine
      ports:
        - name: http
          containerPort: 80
      readinessProbe:
        httpGet:
          path: /
          port: http
      volumeMounts:
        - name: web-content
          mountPath: /usr/share/nginx/html
    - name: writer
      image: busybox:1.38.0
      command: ["sh", "-c", "while true; do date > /work/index.html; sleep 5; done"]
      volumeMounts:
        - name: web-content
          mountPath: /work
  volumes:
    - name: web-content
      emptyDir: {}
```

`emptyDir` starts empty when the Pod is assigned to a node. Both containers mount it at different paths. NGINX reads the file under its document root; the writer replaces it every five seconds. When the Pod is removed, the `emptyDir` contents are removed too.

## Hands-on lab

### Prerequisites

- A disposable Kubernetes cluster and working `kubectl` context.
- Permission to create Pods in the current namespace.
- Enough capacity to pull and run the two small images.

Save the manifest above as `sidecar-pod.yaml`, then run:

```bash
kubectl apply -f sidecar-pod.yaml
kubectl wait --for=condition=Ready pod/web-with-writer --timeout=120s
kubectl get pod web-with-writer
kubectl logs web-with-writer -c writer --tail=3
kubectl port-forward pod/web-with-writer 8082:80
```

In another terminal, run `curl http://127.0.0.1:8082/`. Expected: a date string, which changes about every five seconds. The `-c writer` flag chooses the sidecar container for logs. Stop the port-forward with `Ctrl+C`.

Cleanup: `kubectl delete -f sidecar-pod.yaml`.

## Common errors

| Symptom | Cause to check | First diagnostic |
| --- | --- | --- |
| Pod is `0/2` Ready | One container or its probe is not ready. | `kubectl describe pod web-with-writer` |
| NGINX returns a default page | The helper and NGINX do not mount the same volume path, or the writer command failed. | `kubectl logs web-with-writer -c writer` |
| `CrashLoopBackOff` on writer | Shell command or image configuration is invalid. | `kubectl logs web-with-writer -c writer --previous` |
| Sidecar cannot bind a port | Another container in the Pod already owns that port. | Inspect both container port and process settings. |

## Production guidance

Account for the sum of all container resource requests when scheduling the Pod. Give every container a clear owner and purpose. Sidecars can add startup time, resource cost, security surface, and correlated failure. Prefer a platform-managed sidecar or separate workload when it offers a cleaner lifecycle.

Use separate readiness and liveness behavior where needed. A sidecar that is essential to serving traffic should affect readiness; a helper that is not required for the main service should not accidentally block it. Restrict each container's user, capabilities, filesystem access, and network permissions.

## Interview questions

1. What do containers in one Pod share? They share Pod networking and may share mounted volumes, but not one filesystem by default.
2. Why not put every related service in one Pod? That couples scaling, deployment, resources, and failure handling.
3. How do you see logs from one container? Use `kubectl logs <pod> -c <container>`.

## References

- [Kubernetes Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Share process namespace between containers](https://kubernetes.io/docs/tasks/configure-pod-container/share-process-namespace/)
- [Sidecar containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)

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
