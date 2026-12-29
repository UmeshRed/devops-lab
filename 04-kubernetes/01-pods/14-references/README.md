# Pod references

Use upstream documentation for exact API behavior and version-specific features.

| Reference | Useful for |
| --- | --- |
| [Pods concept](https://kubernetes.io/docs/concepts/workloads/pods/) | Pod purpose, shared resources, and container patterns. |
| [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) | Phases, conditions, restart behavior, and termination. |
| [Container probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) | Startup, readiness, and liveness probe design. |
| [Pod API reference](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/) | Field names and types for the Pod API. |
| [kubectl run reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_run/) | Supported flags for creating a Pod from the command line. |

The lab uses an explicitly versioned NGINX image tag. In production, use an approved, scanned artifact and prefer an immutable digest so the referenced image cannot change behind the manifest.
