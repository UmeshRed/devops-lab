# Pod lab

Create one NGINX Pod, inspect its state, access it through a local port forward, and clean it up.

## Prerequisites

- A development Kubernetes cluster, such as kind or minikube.
- `kubectl` configured for that cluster.
- Permission to create and delete Pods in the current namespace.
- `curl` installed locally for the HTTP check.

Confirm your target:

```bash
kubectl config current-context
kubectl get nodes
```

Make sure the context is disposable or appropriate for this exercise and a node is `Ready`.

## Create the Pod

Save the annotated manifest from [the YAML lesson](../04-yaml/README.md) as `pod.yaml`, then run:

```bash
kubectl apply -f pod.yaml
kubectl wait --for=condition=Ready pod/web-pod --timeout=120s
kubectl get pod web-pod -o wide
```

`apply -f` submits the manifest. `wait` checks for the `Ready` condition and gives up after 120 seconds. `-o wide` includes the Pod IP and node.

Expected status looks similar to:

```text
NAME      READY   STATUS    RESTARTS   AGE
web-pod   1/1     Running   0          ...
```

Age and Pod IP vary. `1/1` means the Pod has one ready container; it is distinct from the `Running` phase.

## Inspect and access it

```bash
kubectl describe pod web-pod
kubectl logs pod/web-pod
kubectl port-forward pod/web-pod 8081:80
```

Run `port-forward` in one terminal. In a second terminal:

```bash
curl -I http://127.0.0.1:8081/
```

Expected: an HTTP `200` response. Stop port forwarding with `Ctrl+C`. It creates a temporary local path for learning; it does not expose a production service.

Try executing a command inside the container:

```bash
kubectl exec pod/web-pod -- sh -c 'echo hello-from-the-pod > /tmp/lab.txt'
kubectl exec pod/web-pod -- cat /tmp/lab.txt
```

Expected output is `hello-from-the-pod`. This file is in the container's writable layer and is not persistent storage.

## Cleanup

```bash
kubectl delete -f pod.yaml
kubectl get pod web-pod
```

Expected: the delete reports `pod "web-pod" deleted`; the final get reports `NotFound`. A standalone Pod does not reappear after deletion because no controller owns it.
