# Rbac: YAML example

## A service account can read Pods only in its own namespace

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: pod-reader
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader
subjects:
  - kind: ServiceAccount
    name: pod-reader
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

## Inspect and verify

```sh
kubectl auth can-i list pods --as=system:serviceaccount:default:pod-reader -n default; kubectl auth can-i delete pods --as=system:serviceaccount:default:pod-reader -n default
```

Save the manifest as `rbac.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f rbac.yaml` after confirming that the referenced API and dependencies exist.
