# Pod cheat sheet

```bash
# Create and wait for readiness
kubectl apply -f pod.yaml
kubectl wait --for=condition=Ready pod/web-pod --timeout=120s

# Inspect placement, conditions, events, and output
kubectl get pod web-pod -o wide
kubectl describe pod web-pod
kubectl logs pod/web-pod

# If it restarted, inspect the previous container instance
kubectl logs pod/web-pod -c web --previous

# Remove the standalone Pod
kubectl delete -f pod.yaml
```

Remember: `Running` does not equal `Ready`; a standalone Pod does not get replaced after deletion; and container filesystem changes disappear with the container unless stored on a mounted volume.
