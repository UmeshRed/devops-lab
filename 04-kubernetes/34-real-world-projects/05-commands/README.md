# Real-world Projects: commands

Use read-only inspection before editing resources. Add `-n NAMESPACE` to namespaced objects; cluster-scoped resources such as Nodes and StorageClasses do not use a namespace.

```sh
kubectl apply -k ./; kubectl rollout status deployment/NAME -n NAMESPACE; kubectl get pods,svc,pvc -n NAMESPACE
```

## Command sequence

1. Confirm the current context and namespace.
2. Get the object and its related objects.
3. Describe it to read conditions and recent events.
4. Read container logs when the failure is inside a Pod.
5. Make one scoped change and repeat the same inspection.

Avoid `-o yaml` on Secrets or other objects that may contain sensitive values.
