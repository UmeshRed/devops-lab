# Commands: Ansible

This section teaches commands for Ansible. Use the [module guide](../README.md) for the larger system model.

## Inspect

```bash
ansible localhost -i localhost, -c local -m ping
```

This checks Ansible connectivity to localhost without SSH; this is not ICMP. Run it against the intended context. Prefer narrow read-only commands during diagnosis, and review the exact target before executing a change.
