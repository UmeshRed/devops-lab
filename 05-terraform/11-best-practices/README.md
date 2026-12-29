# Best practices: Terraform

This section teaches best practices for Terraform. Use the [module guide](../README.md) for the larger system model.

## Practical habits

- Confirm context before changing state.
- Prefer small, reviewable changes.
- Keep credentials out of source and logs.
- Preserve evidence before restarting or deleting resources.
- Verify the behavior users care about.

## Reason

Protect remote state, use locking, review plans, pin providers, isolate environments, and scope credentials.
