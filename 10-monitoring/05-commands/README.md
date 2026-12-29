# Commands: Monitoring

This section teaches commands for Monitoring. Use the [module guide](../README.md) for the larger system model.

## Inspect

```bash
curl -I http://127.0.0.1:8080/health
```

This sends a local HTTP HEAD request where a service exposes that health path. Run it against the intended context. Prefer narrow read-only commands during diagnosis, and review the exact target before executing a change.
