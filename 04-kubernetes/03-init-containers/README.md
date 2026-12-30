# Init containers

## Why init containers exist

An init container performs setup that must finish before the regular application containers start. Kubernetes runs init containers in order. Each must complete successfully before the next one starts. If one fails, the kubelet retries it according to the Pod restart policy; the application containers remain unstarted until initialization succeeds.

Use init containers for bounded setup such as preparing files on a shared volume or checking that a required endpoint is reachable. They are not a general replacement for application retries or a way to hide dependency failures.

## Explain it simply

Before a restaurant opens, staff unlock the door, set tables, and prepare ingredients. Customers enter only after setup finishes. Init containers are those setup steps; application containers are the restaurant opening for service.

```mermaid
sequenceDiagram
  participant K as Kubelet
  participant I1 as Init container 1
  participant I2 as Init container 2
  participant A as App container
  K->>I1: Start first setup step
  I1-->>K: Exit successfully
  K->>I2: Start next setup step
  I2-->>K: Exit successfully
  K->>A: Start application containers
```

## Example: prepare a page before NGINX starts

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-after-init
  labels:
    app: web-after-init
spec:
  initContainers:
    - name: create-page
      image: busybox:1.36.1
      command: ["sh", "-c", "echo 'Prepared by init container' > /work/index.html"]
      volumeMounts:
        - name: web-content
          mountPath: /work
  containers:
    - name: web
      image: nginx:1.31.11-alpine
      ports:
        - name: http
          containerPort: 80
      volumeMounts:
        - name: web-content
          mountPath: /usr/share/nginx/html
  volumes:
    - name: web-content
      emptyDir: {}
```

The init container writes one file to `emptyDir` and exits. Kubernetes then starts NGINX with the same volume mounted at its document root. The init container does not stay running beside NGINX.

## Hands-on lab

### Prerequisites

- A development cluster and a known `kubectl` context.
- Permission to create Pods and pull the referenced images.

Save the YAML as `web-after-init.yaml` and run:

```bash
kubectl apply -f web-after-init.yaml
kubectl wait --for=condition=Ready pod/web-after-init --timeout=120s
kubectl get pod web-after-init
kubectl logs web-after-init -c create-page
kubectl port-forward pod/web-after-init 8083:80
```

Then run `curl http://127.0.0.1:8083/` in another terminal. Expected: `Prepared by init container`. The Pod status should show `1/1` ready for the regular container; the completed init container appears separately in Pod details. Stop forwarding with `Ctrl+C`.

Cleanup: `kubectl delete -f web-after-init.yaml`.

## Debugging init failures

If the Pod remains `Init:0/1`, inspect `kubectl describe pod web-after-init` and `kubectl logs web-after-init -c create-page`. Check image pulls, command exit status, volume mounts, and permissions. Init containers have no readiness probe: successful completion is their readiness condition.

Changing an init container image on a live Pod does not rerun completed initialization. Update the workload's Pod template so its controller creates a new Pod.

## Production guidance

Keep init work bounded and repeatable. It may run again after a Pod is recreated, so do not assume it runs exactly once across the life of an application. Avoid putting credentials in command arguments or logs. If setup depends on another service, use a bounded retry with clear failure output and a sane deadline.

## Interview questions

1. Do init containers run in parallel? No, they run sequentially in listed order.
2. Can the main application start before init succeeds? No.
3. What should you inspect when a Pod is stuck in `Init`? The init container's events, current/previous logs, exit status, image, command, and volume mounts.

## References

- [Init containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
- [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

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
