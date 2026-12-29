# YAML: Monitoring

This section teaches yaml for Monitoring. Use the [module guide](../README.md) for the larger system model.

## Configuration example

```yaml
scrape_configs:
  - job_name: service
    static_configs:
      - targets: ["127.0.0.1:9090"]
```

Many monitoring tools use YAML for scrape targets, exporters, or telemetry pipelines. Indentation groups values under their parent keys. Before applying a YAML file, check its schema, target scope, credentials, and whether it changes external state.
