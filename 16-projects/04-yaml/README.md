# YAML: Projects

This section teaches yaml for Projects. Use the [module guide](../README.md) for the larger system model.

## Configuration example

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
```

Compose YAML can describe a local multi-container project when the example needs multiple services. Indentation groups values under their parent keys. Before applying a YAML file, check its schema, target scope, credentials, and whether it changes external state.
