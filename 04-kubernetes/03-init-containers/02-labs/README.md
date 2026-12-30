# Init containers: Labs

Run ordered setup tasks to completion before application containers start. Use them for configuration rendering, permission preparation, and dependency checks that are safe to retry.

## What to learn here

Use a disposable namespace and record the starting state. Apply one small change, observe status and events, then clean up only the resources created by the exercise.

## Practice and verification

```sh
kubectl describe pod POD; kubectl logs POD -c INIT_CONTAINER; kubectl get pod POD -o yaml
```

Use a disposable namespace for changes. Capture the resource status and recent events before and after the exercise; state what success looks like and how to return the lab to its starting state. For a failure exercise, change only one input at a time and use the event or status message to confirm the cause.

## Operational note

An init container that waits for a dependency can delay startup indefinitely. Give it bounded retries or a deadline and make the dependency available before rollout.

## References

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
