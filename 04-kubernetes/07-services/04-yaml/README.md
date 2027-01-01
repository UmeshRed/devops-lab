# Services: YAML example

## A ClusterIP Service targeting named Pod ports

The manifest uses a stable Kubernetes API where one exists. Review object names, namespaces, selectors, ports, references, and lifecycle behavior before applying it.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: http
```

## Inspect and verify

```sh
kubectl get service web; kubectl get endpointslices -l kubernetes.io/service-name=web; kubectl port-forward service/web 8080:80
```

Save the manifest as `services.yaml`. For a dry-run and schema check, run `kubectl apply --dry-run=server -f services.yaml` after confirming that the referenced API and dependencies exist.
