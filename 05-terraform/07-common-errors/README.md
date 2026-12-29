# Common errors: Terraform

This section teaches common errors for Terraform. Use the [module guide](../README.md) for the larger system model.

## Symptom

`resource will be replaced`

## First checks

Inspect the planned attribute diff, provider behavior, and state address before approving replacement.

## Prevention

Make context and expected state explicit. Preserve logs and events before restarting or deleting a failing resource.
