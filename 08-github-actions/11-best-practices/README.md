# Best practices: GitHub Actions

This section teaches best practices for GitHub Actions. Use the [module guide](../README.md) for the larger system model.

## Practical habits

- Confirm context before changing state.
- Prefer small, reviewable changes.
- Keep credentials out of source and logs.
- Preserve evidence before restarting or deleting resources.
- Verify the behavior users care about.

## Reason

Restrict GITHUB_TOKEN permissions, pin actions, protect environments, and guard secrets from untrusted code.
