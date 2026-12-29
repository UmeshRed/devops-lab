# Commands: Kubernetes

This section teaches commands for Kubernetes. Use the [module guide](../README.md) for the larger system model.

## Inspect

```bash
kubectl get pods -A
```

This lists Pods across namespaces; verify the intended context first. Run it against the intended context. Prefer narrow read-only commands during diagnosis, and review the exact target before executing a change.
