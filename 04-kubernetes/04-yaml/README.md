# YAML: Kubernetes

This section teaches yaml for Kubernetes. Use the [module guide](../README.md) for the larger system model.

## Configuration example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: example
```

Kubernetes manifests are YAML representations of API objects; controllers act on accepted desired state. Indentation groups values under their parent keys. Before applying a YAML file, check its schema, target scope, credentials, and whether it changes external state.
