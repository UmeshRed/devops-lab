# Deployment lab

This lab creates a small web Deployment, checks readiness, scales replicas, changes the image, rolls back, and removes all resources.

## Prerequisites

- A disposable or development Kubernetes cluster and a working `kubectl` context.
- Permission to create Deployments and Pods in the current namespace.
- Capacity for four small NGINX Pods during the scale step.

Check the target before changing it:

```bash
kubectl config current-context
kubectl get nodes
```

Expected: the context is the cluster you intend to use, and at least one node is `Ready`.

## Run the lab

Create `deployment.yaml` using the complete annotated manifest in [the YAML lesson](../04-yaml/README.md), then run:

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/web --timeout=120s
kubectl get deployment web
kubectl get pods -l app=web
```

Expected: `READY`, `UP-TO-DATE`, and `AVAILABLE` each show `3` on the Deployment.

Forward a local port and request the page. Run the forward command in one terminal and `curl` in another:

```bash
kubectl port-forward deployment/web 8080:80
curl -I http://127.0.0.1:8080/
```

Expected: an HTTP `200` response. Stop `port-forward` with `Ctrl+C`.

Scale, update, and roll back:

```bash
kubectl scale deployment/web --replicas=4
kubectl rollout status deployment/web --timeout=120s
kubectl set image deployment/web web=nginx:1.31.11-alpine-slim
kubectl rollout status deployment/web --timeout=120s
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
kubectl rollout status deployment/web --timeout=120s
```

Expected: scaling reaches four available Pods; the image change creates a new revision; undo returns to the preceding revision. If a rollout fails, inspect Pods and events using the [troubleshooting guide](../08-troubleshooting/README.md).

## Cleanup

```bash
kubectl delete -f deployment.yaml
```

Expected: the Deployment is deleted, along with the ReplicaSets and Pods it owns. This cleanup works even though the lab scaled the live object to four; deletion is based on the manifest's object identity.
