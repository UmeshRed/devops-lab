# Best practices: Ansible

This section teaches best practices for Ansible. Use the [module guide](../README.md) for the larger system model.

## Practical habits

- Confirm context before changing state.
- Prefer small, reviewable changes.
- Keep credentials out of source and logs.
- Preserve evidence before restarting or deleting resources.
- Verify the behavior users care about.

## Reason

Use scoped inventories, secret vaults, pinned collections, staged changes, and idempotent modules.
