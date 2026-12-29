# YAML: Linux

This section teaches yaml for Linux. Use the [module guide](../README.md) for the larger system model.

## Configuration example

```yaml
inventory:
  web:
    ansible_host: 192.0.2.10
```

Linux itself does not use YAML for general system configuration; fleet automation often uses YAML inventory and playbooks. Indentation groups values under their parent keys. Before applying a YAML file, check its schema, target scope, credentials, and whether it changes external state.
