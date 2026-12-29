# Production: Terraform

This section teaches production for Terraform. Use the [module guide](../README.md) for the larger system model.

## Production concerns

Protect remote state, use locking, review plans, pin providers, isolate environments, and scope credentials.

## Failure response

Inspect the planned attribute diff, provider behavior, and state address before approving replacement.

A runbook should name an owner, a user-visible success signal, a safe mitigation, and evidence to retain after an incident.
