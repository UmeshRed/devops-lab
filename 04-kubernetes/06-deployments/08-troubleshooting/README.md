# Troubleshooting Deployments

Use this sequence to gather evidence before changing a live workload.

## 1. Check the desired and observed counts

```bash
kubectl get deployment web
kubectl get replicasets -l app=web
kubectl get pods -l app=web -o wide
```

Compare desired replicas with ready and available replicas. The ReplicaSet list helps show whether the new revision is gaining Pods while the old one is shrinking.

## 2. Read conditions and events

```bash
kubectl describe deployment web
kubectl get events --sort-by=.metadata.creationTimestamp
```

Events commonly reveal scheduling failures, image pulls, failed probes, and policy rejections. They are time-limited; collect them early during an incident.

## 3. Inspect one unhealthy Pod

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
```

Replace the placeholder with a Pod name from `kubectl get pods`. `--previous` is useful after a container restart. If a Pod has multiple containers, add `-c <container-name>` to `kubectl logs`.

## 4. Form and verify a cause

- **Pending**: compare requests with node capacity; inspect scheduling events.
- **Image pull failure**: verify tag spelling, registry reachability, and pull secret attachment.
- **Probe failure**: confirm the container listens on the configured port and the path returns a successful response.
- **Repeated exit**: inspect current and previous logs, exit code, and termination reason.
- **New version not progressing**: inspect the newest ReplicaSet and whether old Pods remain available.

Change one cause at a time, apply the reviewed fix, then watch `kubectl rollout status`. Confirm service behavior after the rollout. A green rollout condition means Kubernetes considers Pods available; it does not prove the application meets its service objectives.
