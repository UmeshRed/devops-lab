# Daemonsets: YAML example

## A harmless lab DaemonSet to observe one Pod per eligible node

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-placement-lab
spec:
  selector:
    matchLabels:
      app: node-placement-lab
  template:
    metadata:
      labels:
        app: node-placement-lab
    spec:
      containers:
        - name: sleeper
          image: busybox:1.38.0
          command: ["sh", "-c", "echo scheduled-on-$(hostname); sleep 3600"]
```

This is a placement exercise, not a production node agent. Real node agents may need host mounts, elevated capabilities, or host networking; add only requirements documented by the approved agent and cluster security policy.

## Inspect and verify

```sh
kubectl get daemonset node-placement-lab; kubectl get pods -l app=node-placement-lab -o wide
```

Save the manifest as `daemonsets.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f daemonsets.yaml` after confirming that the referenced API and dependencies exist.
