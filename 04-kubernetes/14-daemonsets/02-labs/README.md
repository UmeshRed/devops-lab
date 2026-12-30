# DaemonSets: Labs

A DaemonSet ensures a Pod runs on each eligible node, or on a selected subset. Common uses include node-level logging, monitoring, networking, and storage agents.

## What to learn here

Use a disposable namespace and record the starting state. Apply one small change, observe status and events, then clean up only the resources created by the exercise.

## Practice and verification

```sh
kubectl get daemonset -A; kubectl describe daemonset NAME -n NAMESPACE; kubectl get pods -o wide
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

Tolerations and node selectors determine where an agent lands. Review privileged access and host mounts carefully because node agents often have broad impact.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
