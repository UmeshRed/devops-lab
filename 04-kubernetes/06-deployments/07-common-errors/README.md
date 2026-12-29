# Common Deployment errors

| Error or symptom | Root cause to check | First response |
| --- | --- | --- |
| `ImagePullBackOff` | Invalid tag, registry outage, rate limit, or missing pull credentials. | `kubectl describe pod <pod>` and inspect the Events section; correct the image or registry credentials. |
| `Pending` Pods | Requests cannot fit, quota is exhausted, or placement constraints exclude every node. | Describe the Pod and Deployment; inspect node allocatable capacity, taints, affinity, and namespace quota. |
| `CrashLoopBackOff` | The process exits repeatedly, often due to bad configuration or missing dependencies. | Read `kubectl logs <pod> --previous` and inspect the last termination reason. |
| `ProgressDeadlineExceeded` | The new ReplicaSet cannot make enough Pods available before the progress deadline. | Inspect Pod events and readiness failures; fix the cause before retrying. |
| Deployment selector mismatch | Pod template labels do not match `spec.selector.matchLabels`. | Align labels before creation. The selector is immutable after a Deployment exists. |
| New Pods ready but app broken | Readiness reports process availability, not correct business behavior. | Use application health checks and user-facing metrics; rollback if impact is ongoing. |
| Rollout appears stuck after timeout | The client stopped waiting; the controller may still be working. | Check `kubectl rollout status` again and inspect conditions, Pods, and Events. |

An error message narrows the search; it does not always identify the underlying cause. Use the [troubleshooting sequence](../08-troubleshooting/README.md) to confirm the cause before changing production state.
