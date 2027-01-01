# Observability: lab

This exercise is scoped to a disposable namespace. Check `kubectl config current-context` first and use a namespace where you can safely create and delete the listed objects.

## Exercise

1. Create or select a namespace named `k8s-observability`.
2. Apply the smallest manifest in the chapter’s [YAML section](../04-yaml/README.md), adjusting names to that namespace.
3. Run the inspection commands below and record the resource status, events, and related objects.
4. Change one relevant field, predict the effect, then compare the observed result.

```sh
kubectl describe pod POD; kubectl logs POD -c CONTAINER --since=10m; kubectl top pods -A
```

## Expected evidence

The target object should show a status that matches the requested behavior. For this topic, pay particular attention to: conditions; events; metrics; logs; traces; startupProbe; readinessProbe; livenessProbe. If the result differs, use the [troubleshooting section](../08-troubleshooting/README.md) before making another change.

## Cleanup

Delete only the resources created for this exercise with `kubectl delete -f FILE` or the exact named objects. Confirm the namespace contains no lab objects before reusing it.
