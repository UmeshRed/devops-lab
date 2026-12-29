# Pod YAML

Save this as `pod.yaml`. Each inline comment explains the purpose of its field.

```yaml
apiVersion: v1 # Core Kubernetes API version that contains the Pod resource.
kind: Pod # Resource type: one scheduled group of containers.
metadata:
  name: web-pod # Stable name for this Pod object.
  labels:
    app: web-pod # Key-value metadata used by queries and future Services.
spec:
  restartPolicy: Always # Restart a failed container in this Pod; this does not recreate a deleted Pod.
  containers:
    - name: web # Container name, used by logs and exec commands.
      image: nginx:1.31.11-alpine # Versioned official image used in this lesson.
      imagePullPolicy: IfNotPresent # Reuse a cached image with this versioned tag.
      ports:
        - name: http # Name that probes or a Service can refer to.
          containerPort: 80 # Port the NGINX process listens on inside the container.
          protocol: TCP # Transport protocol for this container port.
      readinessProbe:
        httpGet:
          path: / # Ask NGINX for its home page.
          port: http # Use the named container port above.
        periodSeconds: 5 # Check readiness every five seconds.
      resources:
        requests:
          cpu: 50m # Request 0.05 CPU core for scheduling.
          memory: 64Mi # Request 64 MiB of memory for scheduling.
        limits:
          cpu: 250m # Limit usage to 0.25 CPU core.
          memory: 128Mi # Limit memory use to 128 MiB.
```

The `metadata.labels` field does not make the Pod discoverable outside Kubernetes by itself; a Service or another selector-based object can use the label. `containerPort` documents a port and supports named-port references, but it does not publish the Pod to the internet.

Requests are scheduling inputs. Limits cap container use. These values are small lab examples, not universal sizing guidance. Measure the actual application before setting production values.

This direct Pod is useful for learning. Change a Pod template through its controller in normal application operations; direct Pods are not the durable source of a release.
