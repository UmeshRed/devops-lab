# Deployment commands

Run commands in the namespace and cluster selected by your current `kubectl` context. Use `kubectl -n <namespace>` before a command when the object is elsewhere.

| Command | Explanation |
| --- | --- |
| `kubectl get deployments` | List Deployments and their ready, desired, updated, and available counts. |
| `kubectl describe deployment web` | Show spec, conditions, and recent events for `web`. |
| `kubectl get replicasets -l app=web` | List ReplicaSets matching the application label. |
| `kubectl get pods -l app=web -o wide` | Show matching Pods plus node placement. `-o wide` adds columns. |
| `kubectl rollout status deployment/web --timeout=120s` | Wait up to 120 seconds for the current revision to complete. |
| `kubectl rollout history deployment/web` | List retained revisions. |
| `kubectl rollout undo deployment/web` | Restore the previous Pod template revision. |
| `kubectl scale deployment/web --replicas=4` | Set the desired Pod count to four. |
| `kubectl set image deployment/web web=nginx:1.31.11-alpine-slim` | Change container `web`'s image and trigger a rollout. |
| `kubectl logs deployment/web` | Read logs from a Pod selected through this Deployment. |
| `kubectl get events --sort-by=.metadata.creationTimestamp` | Sort recent events by their recorded timestamp. |
| `kubectl delete -f deployment.yaml` | Delete the resource described by the local manifest. |

## Inspect one object as data

```bash
kubectl get deployment web -o yaml
kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

`-o yaml` prints the full object, including server-managed fields. The JSONPath command prints the first container's image and a newline, which is handy in scripts.
