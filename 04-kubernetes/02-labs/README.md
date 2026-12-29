# Labs: Kubernetes

This section teaches labs for Kubernetes. Use the [module guide](../README.md) for the larger system model.

## Goal

Perform a bounded, read-only check. Confirm the target context first.

## Steps

1. Run `kubectl get pods -A`.
2. Expected result: lists Pods across namespaces; verify the intended context first.
3. Record what it tells you and one thing it does not prove.

## Cleanup

This check creates no resources, so there is nothing to clean up. Use a disposable environment for any state-changing exercise.
