# Multi-container Pod commands

| Command | Explanation |
| --- | --- |
| `kubectl get pod web-with-writer` | Shows phase, ready-container count, restarts, and age. |
| `kubectl describe pod web-with-writer` | Shows per-container state, probes, mounts, and events. |
| `kubectl logs web-with-writer -c writer` | Reads the sidecar's stdout/stderr; `-c` selects the container. |
| `kubectl logs web-with-writer -c writer --previous` | Reads the previous terminated sidecar instance, when one exists. |
| `kubectl exec pod/web-with-writer -c web -- nginx -t` | Runs a command in the web container; `--` separates kubectl flags from the command. |
| `kubectl port-forward pod/web-with-writer 8082:80` | Maps local port 8082 to Pod port 80 for temporary local inspection. |
| `kubectl delete -f sidecar-pod.yaml` | Removes the Pod and its Pod-scoped `emptyDir`. |

Always specify `-c` for multi-container logs or exec to avoid acting on the wrong container.
