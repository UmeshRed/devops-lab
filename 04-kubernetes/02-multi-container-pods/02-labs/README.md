# Multi-container Pod lab

Run the full manifest from the [chapter guide](../README.md) in a disposable development namespace.

## Prerequisites

- A development cluster and a confirmed `kubectl` context.
- Permission to create and delete Pods.
- Enough capacity to run NGINX and BusyBox.

## Steps

1. Save the chapter's `web-with-writer` manifest as `sidecar-pod.yaml`.
2. Run `kubectl apply -f sidecar-pod.yaml`.
3. Wait with `kubectl wait --for=condition=Ready pod/web-with-writer --timeout=120s`.
4. Run `kubectl get pod web-with-writer` and confirm `2/2` Ready.
5. Run `kubectl logs web-with-writer -c writer --tail=3` to inspect the sidecar.
6. Forward the web port with `kubectl port-forward pod/web-with-writer 8082:80`; in another terminal use `curl http://127.0.0.1:8082/`.

Expected: the response is a date string, refreshed about every five seconds. Stop port-forwarding with `Ctrl+C`.

## Cleanup

Run `kubectl delete -f sidecar-pod.yaml`. Confirm `kubectl get pod web-with-writer` reports NotFound. The Pod's `emptyDir` is deleted with it.
