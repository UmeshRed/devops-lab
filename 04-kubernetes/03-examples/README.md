# Examples: Kubernetes

This section teaches examples for Kubernetes. Use the [module guide](../README.md) for the larger system model.

## Scenario

A Deployment maintains API replicas while a Service gives clients a stable network endpoint.

## Small inspection example

Run `kubectl get pods -A` to lists Pods across namespaces; verify the intended context first. This is one piece of evidence, not a complete health check. Review the command's target and permissions before using it in an operational workflow.
