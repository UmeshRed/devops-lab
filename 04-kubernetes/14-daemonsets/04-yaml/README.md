# DaemonSets: YAML

A DaemonSet ensures a Pod runs on each eligible node, or on a selected subset. Common uses include node-level logging, monitoring, networking, and storage agents.

## What to learn here

Start from the smallest valid manifest and annotate the fields that control behavior. Render or validate the manifest, apply it, then compare the submitted spec with live status.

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
