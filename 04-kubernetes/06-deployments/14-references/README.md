# Deployment references

These upstream references are the source of truth for API behavior. Kubernetes behavior can vary by version; check the documentation matching the cluster you operate.

| Reference | Use it for |
| --- | --- |
| [Deployments concept](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) | Deployment behavior, rollout strategy, conditions, and revision history. |
| [Run a stateless application](https://kubernetes.io/docs/tasks/run-application/run-stateless-application-deployment/) | A guided deployment task using `kubectl`. |
| [Configure liveness, readiness, and startup probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) | Probe semantics and configuration details. |
| [Resource management for Pods and containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) | CPU and memory requests and limits. |
| [Official NGINX image](https://hub.docker.com/_/nginx) | Supported image variants, tags, and image behavior. |

The lab uses versioned NGINX tags so the example names a specific upstream release. For production, select and pin the artifact approved by your organization, preferably by immutable digest.
