# Pod commands

Run these against the intended context and namespace. Add `-n <namespace>` after `kubectl` when the Pod is outside the current namespace.

| Command | What it does |
| --- | --- |
| `kubectl apply -f pod.yaml` | Creates or updates the resource described in a file. |
| `kubectl get pods` | Lists Pods in the current namespace. |
| `kubectl get pod web-pod -o wide` | Adds Pod IP and node columns to the output. |
| `kubectl describe pod web-pod` | Shows specification, conditions, container states, and recent events. |
| `kubectl logs pod/web-pod` | Prints the container's standard output and error. |
| `kubectl logs pod/web-pod -c web --previous` | Prints logs from the preceding terminated instance of container `web`, if available. |
| `kubectl exec pod/web-pod -- <command>` | Runs a command in the container after `--`. |
| `kubectl wait --for=condition=Ready pod/web-pod --timeout=120s` | Waits up to 120 seconds for the Pod Ready condition. |
| `kubectl port-forward pod/web-pod 8081:80` | Forwards local port 8081 to port 80 on this Pod. |
| `kubectl delete -f pod.yaml` | Deletes the Pod described in the file. |

`-o wide` is a display option. `-c` selects a container in a multi-container Pod. `--previous` selects the last terminated container instance. `--` separates kubectl options from the command being executed inside the container.
