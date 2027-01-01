# Secrets: YAML example

## A clearly fake lab credential scoped to one container

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-lab-credentials
type: Opaque
stringData:
  username: learner
  password: training-only-not-a-credential
---
apiVersion: v1
kind: Pod
metadata:
  name: secret-consumer
spec:
  containers:
    - name: app
      image: busybox:1.38.0
      command: ["sh", "-c", "test -n "$DB_USER" && test -n "$DB_PASSWORD" && echo 'credential references are present' && sleep 3600"]
      env:
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: database-lab-credentials
              key: username
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: database-lab-credentials
              key: password
```

This file contains deliberately fake lab data. Never use these values for an application. A Secret manifest is still readable source material; use a managed secret workflow for real credentials and do not commit real Secret manifests.

## Inspect and verify

```sh
kubectl get pod secret-consumer; kubectl logs pod/secret-consumer
```

Save the manifest as `secrets.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f secrets.yaml` after confirming that the referenced API and dependencies exist.
