# Best practices: Docker

This section teaches best practices for Docker. Use the [module guide](../README.md) for the larger system model.

## Practical habits

- Confirm context before changing state.
- Prefer small, reviewable changes.
- Keep credentials out of source and logs.
- Preserve evidence before restarting or deleting resources.
- Verify the behavior users care about.

## Reason

Use trusted pinned images, scan artifacts, avoid secrets in layers, set resource limits, and centralize logs.
