# Troubleshooting: Kubernetes

This section teaches troubleshooting for Kubernetes. Use the [module guide](../README.md) for the larger system model.

## Investigation sequence

1. Confirm target and scope.
2. Record the symptom and recent change.
3. Run `kubectl get pods -A`; expected: lists Pods across namespaces; verify the intended context first.
4. Check likely causes: Read Pod events and compare requests and placement rules with node capacity, taints, quota, and storage.
5. Choose a reversible mitigation and verify user-visible behavior.

Separate observations from hypotheses in the incident record.
