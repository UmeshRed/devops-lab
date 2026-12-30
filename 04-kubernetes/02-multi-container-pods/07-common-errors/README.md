# Common multi-container Pod errors

| Symptom | Likely cause | Check |
| --- | --- | --- |
| Pod shows `1/2` Ready | Sidecar is not running, or the application probe fails. | `kubectl describe pod <pod>` and inspect events per container. |
| Web response is 404 | Writer has not created the file, or volume paths/names differ. | `kubectl logs <pod> -c writer`; inspect mounts. |
| `CrashLoopBackOff` on one container | Invalid command, missing executable, or repeated process exit. | `kubectl logs <pod> -c <container> --previous`. |
| `bind: address already in use` | Two processes use the same port in the shared Pod network namespace. | Check listener ports in both container configurations. |
| Sidecar cannot write shared files | Volume mount is missing or filesystem permissions conflict. | Compare `volumeMounts` and container UID/GID. |
| Pod is `Pending` | Combined requests or placement rules cannot fit a node. | Pod events and node allocatable capacity. |

Gather the relevant container's logs before deleting the Pod; otherwise the failure evidence may disappear.
