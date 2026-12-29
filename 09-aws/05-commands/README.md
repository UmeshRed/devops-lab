# Commands: AWS

This section teaches commands for AWS. Use the [module guide](../README.md) for the larger system model.

## Inspect

```bash
aws sts get-caller-identity
```

This read-only check of the account and principal behind current credentials. Run it against the intended context. Prefer narrow read-only commands during diagnosis, and review the exact target before executing a change.
