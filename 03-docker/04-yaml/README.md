# YAML: Docker

This section teaches yaml for Docker. Use the [module guide](../README.md) for the larger system model.

## Configuration example

```yaml
services:
  web:
    image: nginx:1.31.11-alpine
```

Compose YAML describes local multi-container applications; Dockerfiles describe image builds. Indentation groups values under their parent keys. Before applying a YAML file, check its schema, target scope, credentials, and whether it changes external state.
