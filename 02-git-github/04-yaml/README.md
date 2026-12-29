# YAML: Git and GitHub

This section teaches yaml for Git and GitHub. Use the [module guide](../README.md) for the larger system model.

## Configuration example

```yaml
name: verify
on:
  pull_request:
jobs:
  checks:
    runs-on: ubuntu-latest
```

YAML configures GitHub Actions; Git stores snapshots and does not require YAML. Indentation groups values under their parent keys. Before applying a YAML file, check its schema, target scope, credentials, and whether it changes external state.
