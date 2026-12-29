# Common errors: Kubernetes

This section teaches common errors for Kubernetes. Use the [module guide](../README.md) for the larger system model.

## Symptom

`Pod stuck in Pending`

## First checks

Read Pod events and compare requests and placement rules with node capacity, taints, quota, and storage.

## Prevention

Make context and expected state explicit. Preserve logs and events before restarting or deleting a failing resource.
