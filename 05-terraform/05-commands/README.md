# Commands: Terraform

This section teaches commands for Terraform. Use the [module guide](../README.md) for the larger system model.

## Inspect

```bash
terraform plan
```

This previews changes; run inside a directory with configuration and review before applying. Run it against the intended context. Prefer narrow read-only commands during diagnosis, and review the exact target before executing a change.
