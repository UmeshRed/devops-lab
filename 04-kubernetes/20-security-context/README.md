# Security Context

Set process identity and Linux security controls at Pod and container scope.

## Mental model

Pod-level settings can establish user, group, and filesystem behavior; container-level settings can set capabilities and privilege escalation. Admission policy, runtime, kernel, and volume driver behavior affect enforcement.

The fields to recognize are `runAsNonRoot; runAsUser; runAsGroup; fsGroup; allowPrivilegeEscalation; capabilities; seccompProfile`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl get pod POD -o yaml; kubectl exec POD -c CONTAINER -- id; kubectl describe pod POD
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A Pod can fail to start when an image requires root or a mounted directory is not writable by its configured UID. Inspect events and correct image or volume ownership.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

Pod-level settings can establish user, group, and filesystem behavior; container-level settings can set capabilities and privilege escalation. Admission policy, runtime, kernel, and volume driver behavior affect enforcement.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Security Context](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
