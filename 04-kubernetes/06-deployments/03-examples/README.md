# Deployment examples

## Declarative create or update

Keep `deployment.yaml` in version control and apply it with:

```bash
kubectl apply -f deployment.yaml
```

This is useful when the file is the reviewed source of desired state. Reapplying is safe for ordinary repeated updates, but fields managed by another controller should not be casually overwritten.

## Imperative exploration

For a throwaway exercise, create a starter Deployment with:

```bash
kubectl create deployment web --image=nginx:1.31.11-alpine --replicas=3
kubectl get deployment web
```

This quickly creates an object but hides many choices. Export the resulting object to learn its shape:

```bash
kubectl get deployment web -o yaml
```

Do not copy the entire live output as a clean manifest: it contains server-managed fields such as `resourceVersion`, `uid`, and status.

## Change one field at a time

```bash
kubectl scale deployment/web --replicas=4
kubectl set image deployment/web web=nginx:1.31.11-alpine-slim
```

These commands are useful during investigation and practice. For a Git-managed environment, make the corresponding edit in the reviewed manifest as well, or a later apply can restore old values.

## Preview a manifest change

```bash
kubectl diff -f deployment.yaml
```

`diff` shows the proposed difference from the live object without applying it. It requires API access and may return a nonzero status when differences are found, so automation should interpret that result intentionally.
