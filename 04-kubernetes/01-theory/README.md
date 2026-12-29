# Theory: Kubernetes

This section teaches theory for Kubernetes. Use the [module guide](../README.md) for the larger system model.

## Explain it simply

A service manager keeps the requested number of workers available and replaces missing workers.

## Technical model

Kubernetes stores desired state in API objects and controllers reconcile actual state toward that request.

## Why it matters

Knowing the model helps predict what a change can affect and which evidence to inspect when the result differs from the request.
