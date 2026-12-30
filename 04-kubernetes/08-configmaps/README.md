# ConfigMaps

## The problem they solve

ConfigMaps store non-confidential configuration separately from a container image. A Pod can consume values as environment variables or mount keys as files. This lets the same image run with different settings in different environments.

Do not store passwords, private keys, or tokens in a ConfigMap. Use Kubernetes Secrets with an appropriate encryption and access-control setup, or an external secrets manager.

## Explain it simply

The application image is a reusable appliance. A ConfigMap is the settings card supplied when the appliance is installed. A secret is a locked credential and needs a different protection path.

```mermaid
flowchart LR
  ConfigMap[Non-secret settings] --> PodEnv[Environment variables]
  ConfigMap --> PodFile[Mounted files]
  PodEnv --> App[Application container]
  PodFile --> App
```

## Hands-on lab

Save this as `configmap-demo.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-settings
data:
  greeting: Hello from ConfigMap
  index.html: Page content supplied outside the image
  app.properties: |
    mode=demo
    retries=3
```

Apply and inspect:

```bash
kubectl apply -f configmap-demo.yaml
kubectl get configmap web-settings -o yaml
kubectl describe configmap web-settings
kubectl delete -f configmap-demo.yaml
```

Expected: `data` contains the `greeting` and `index.html` keys and a multiline `app.properties` value. The final command removes the non-secret demo object.

## Consume a ConfigMap

Environment variables are convenient for simple startup configuration. Mounted files suit applications that read configuration files. Environment variable values do not update inside an already-running container when a ConfigMap changes; mounted ConfigMap files update eventually, but the application may still need to reload them. A ConfigMap update does not automatically restart a Pod.

This Pod mounts only `index.html` at NGINX's document root:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-consumer
spec:
  containers:
    - name: web
      image: nginx:1.31.11-alpine
      volumeMounts:
        - name: page
          mountPath: /usr/share/nginx/html
  volumes:
    - name: page
      configMap:
        name: web-settings
        items:
          - key: index.html
            path: index.html
```

The Pod and ConfigMap must be in the same namespace. The `items` mapping projects one key at the named path instead of exposing every ConfigMap key in that directory.

For a rollout tied to config changes, include a checksum or versioned reference in the workload template so the controller creates new Pods. Test reload behavior instead of assuming the process notices a changed file.

## Common errors and debugging

`CreateContainerConfigError` can mean the named ConfigMap or key does not exist in the Pod's namespace. Check `kubectl describe pod <pod>`, confirm the object and key with `kubectl get configmap <name> -o yaml`, and verify the volume or `envFrom` reference spelling.

ConfigMaps are namespace-scoped and have a size limit. Large or binary data belongs in an appropriate artifact or storage system.

## Production guidance

Separate configuration from images, but keep configuration changes reviewed and versioned. Apply least-privilege RBAC because a ConfigMap can reveal internal endpoints or feature settings. Validate schema and defaults, document rollout behavior, and monitor whether the application actually loaded the intended values.

## Interview questions

1. ConfigMap versus Secret? ConfigMap is for non-confidential data; Secret is for sensitive values and must still be protected.
2. What happens when an environment-backed ConfigMap changes? Existing process environment does not change automatically.
3. Does a ConfigMap change roll a Deployment? Not automatically unless the Pod template changes or another rollout mechanism is used.

## References

- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Configure a Pod to use a ConfigMap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/)

## Numbered learning sections

| Section |
| --- |
| [Theory](01-theory/README.md) |
| [Labs](02-labs/README.md) |
| [Examples](03-examples/README.md) |
| [YAML](04-yaml/README.md) |
| [Commands](05-commands/README.md) |
| [Cheat sheets](06-cheatsheets/README.md) |
| [Common errors](07-common-errors/README.md) |
| [Troubleshooting](08-troubleshooting/README.md) |
| [Interview questions](09-interview-questions/README.md) |
| [Real-world](10-real-world/README.md) |
| [Best practices](11-best-practices/README.md) |
| [Production](12-production/README.md) |
| [Diagrams](13-diagrams/README.md) |
| [References](14-references/README.md) |
