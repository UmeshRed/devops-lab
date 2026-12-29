# Common Pod errors

| Symptom | Common cause | First check |
| --- | --- | --- |
| `Pending` | No node fits requests or scheduling rules, or volumes are still being prepared. | `kubectl describe pod <pod-name>` and read Events. |
| `ImagePullBackOff` | Bad image name or tag, registry problem, or missing private-registry credentials. | Inspect Pod Events and verify the image reference and pull secret. |
| `ErrImagePull` | First failed attempt to pull the image; repeated failure often becomes `ImagePullBackOff`. | Check tag spelling, registry reachability, permissions, and rate limits. |
| `CrashLoopBackOff` | Container exits repeatedly; Kubernetes backs off before restarting it. | Read current and `--previous` logs, then inspect the exit reason. |
| `CreateContainerConfigError` | Referenced Secret, ConfigMap, key, or volume configuration is missing or invalid. | Describe the Pod and check referenced object names and keys. |
| `Running` but not `Ready` | Readiness probe fails or another readiness condition is false. | Inspect `kubectl describe pod` and verify probe path, port, and app behavior. |
| `OOMKilled` | Container exceeded its memory limit. | Check termination reason, memory limit, and observed usage. |
| Pod disappeared and did not return | It was a standalone Pod without an owning controller. | Inspect owner references; create it again or use a Deployment for a service. |

Events often identify the next useful check. Avoid deleting a failing Pod before collecting events and logs; the evidence may disappear.
