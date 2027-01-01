# Deployment cheat sheet

## Release

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/web --timeout=120s
kubectl get deployment web
```

Proceed only after the desired replicas are available and application checks pass.

## Investigate

```bash
kubectl get pods -l app=web -o wide
kubectl describe deployment web
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
kubectl get events --sort-by=.metadata.creationTimestamp
```

Replace `<pod-name>` with an actual Pod name. `--previous` reads the last terminated container instance, if one exists.

## Recover

```bash
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
kubectl rollout status deployment/web --timeout=120s
```

Rollback restores a previous Pod template. It cannot reverse database writes or external side effects.
