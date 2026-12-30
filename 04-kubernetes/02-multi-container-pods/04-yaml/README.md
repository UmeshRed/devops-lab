# Multi-container Pod YAML

The full manifest is in the [chapter guide](../README.md). Its shared-volume shape is:

```yaml
spec:
  containers:
    - name: web
      volumeMounts:
        - name: web-content
          mountPath: /usr/share/nginx/html
    - name: writer
      volumeMounts:
        - name: web-content
          mountPath: /work
  volumes:
    - name: web-content
      emptyDir: {}
```

- `spec.containers` lists the application and the helper as separate containers.
- Each `name` identifies a container or volume within the Pod; names must be unique in their list.
- `image` selects the container filesystem and process to start. Pin approved images for production.
- `ports` documents the NGINX listener. It does not create an external network route.
- `readinessProbe.httpGet` checks the web container's HTTP root before marking it ready.
- Each `volumeMounts.name` must match the Pod-level `volumes.name`.
- `mountPath` can differ by container; both paths refer to the same underlying volume.
- The writer's `command` is the process run by the BusyBox container; its loop replaces the file and sleeps between writes.
- `emptyDir` is created for the Pod and removed when the Pod is removed from the node.

The `containerPort` field documents a listener; it does not publish it outside the cluster. The readiness probe in the full manifest checks that NGINX can serve the shared page before the Pod is considered ready.
