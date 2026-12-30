# Common Kubernetes errors

| Symptom | Likely causes | First checks |
| --- | --- | --- |
| `Pending` | Capacity, quota, taint, affinity, or volume constraints. | `kubectl describe pod`; read `FailedScheduling` events. |
| `ImagePullBackOff` | Invalid tag, registry outage, missing credentials, or rate limit. | Pod events, image reference, and imagePullSecret. |
| `CrashLoopBackOff` | Process exits repeatedly or probe causes restarts. | Current/previous logs, exit code, probe events, resource limits. |
| Ready `0/N` | Containers are not ready or a readiness gate is false. | `describe pod`, probe path and port, application behavior. |
| Service has no endpoints | Selector mismatch, no matching Pods, or Pods not ready. | Service selector, Pod labels, EndpointSlices. |
| PVC `Pending` | No matching StorageClass or provisioner, or unsupported access mode. | `describe pvc`, StorageClass, and storage events. |
| `Forbidden` | RBAC or admission policy denied the request. | Exact verb/resource/namespace and the caller identity. |

Do not guess from the short status string alone. Events and object conditions usually provide the next useful evidence. Preserve that evidence before deleting resources.
