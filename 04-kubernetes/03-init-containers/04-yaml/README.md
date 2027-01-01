# Init Containers: YAML example

## A Pod with a completed setup step and a shared page volume

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-web
spec:
  initContainers:
    - name: prepare-content
      image: busybox:1.38.0
      command: ["sh", "-c", "echo 'ready after setup' > /work/index.html"]
      volumeMounts:
        - name: content
          mountPath: /work
  containers:
    - name: web
      image: nginx:1.31.11-alpine
      volumeMounts:
        - name: content
          mountPath: /usr/share/nginx/html
  volumes:
    - name: content
      emptyDir: {}
```

## Inspect and verify

```sh
kubectl apply -f init-web.yaml; kubectl wait --for=condition=Ready pod/init-web --timeout=120s; kubectl logs pod/init-web -c prepare-content
```

Save the manifest as `init-containers.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f init-containers.yaml` after confirming that the referenced API and dependencies exist.
