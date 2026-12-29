# Best practices: AWS

This section teaches best practices for AWS. Use the [module guide](../README.md) for the larger system model.

## Practical habits

- Confirm context before changing state.
- Prefer small, reviewable changes.
- Keep credentials out of source and logs.
- Preserve evidence before restarting or deleting resources.
- Verify the behavior users care about.

## Reason

Prefer roles and short-lived credentials, least privilege, encryption, backups, budgets, and suitable failure-domain design.
