# Kubernetes commands

Always check the current context and namespace before changing cluster state.

| Command | Purpose |
| --- | --- |
| `kubectl config current-context` | Prints the selected cluster context. |
| `kubectl get pods -n <namespace>` | Lists Pods in one namespace. |
| `kubectl get pods -l app=web -o wide` | Filters by label and adds node/IP columns. |
| `kubectl describe pod <name> -n <namespace>` | Shows conditions, container states, and recent events. |
| `kubectl logs <pod> -c <container> --previous` | Reads the last terminated container instance when available. |
| `kubectl apply -f file.yaml` | Creates or updates declared resources. |
| `kubectl diff -f file.yaml` | Shows differences from live objects without applying them. |
| `kubectl rollout status deployment/<name> --timeout=120s` | Waits up to 120 seconds for rollout completion. |
| `kubectl get events --sort-by=.metadata.creationTimestamp` | Orders recent namespace events by timestamp. |

Replace angle-bracket placeholders before running. `-n` chooses a namespace, `-l` applies a label selector, and `-o wide` adds columns. Prefer read commands while diagnosing. Review manifests and context before `apply`, `delete`, or `scale`.
