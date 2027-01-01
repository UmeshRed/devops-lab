# Troubleshooting: interview questions

## What problem does this resource solve?

Investigate Kubernetes failures by following evidence across scheduling, container state, networking, storage, and application dependencies.

## How does Kubernetes implement the desired state?

Start with the user symptom, identify the affected object, inspect status and events, then follow its references to controllers and dependencies. Change one variable after forming a testable hypothesis.

## Which fields and commands would you inspect first?

Start with `conditions; events; ownerReferences; EndpointSlices; containerStatuses; PVC status` and use: ` kubectl get events -A --sort-by=.metadata.creationTimestamp; kubectl describe pod POD -n NAMESPACE; kubectl logs POD -c CONTAINER --previous -n NAMESPACE `

## What is a common failure mode?

A restart count is not a diagnosis. Previous logs, termination reason, events, probes, resource pressure, and recent rollout changes establish the cause.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
