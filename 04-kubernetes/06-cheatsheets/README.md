# Kubernetes operations cheat sheet

## Context and health

```bash
kubectl config current-context
kubectl get nodes
kubectl get pods -A
```

## Find the cause

```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> -c <container-name>
kubectl logs <pod-name> -n <namespace> -c <container-name> --previous
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
```

## Review and wait

```bash
kubectl diff -f file.yaml
kubectl apply -f file.yaml
kubectl rollout status deployment/<name> --timeout=120s
```

Replace placeholders. For production, confirm context, change owner, rollback path, and user-visible verification before applying.
