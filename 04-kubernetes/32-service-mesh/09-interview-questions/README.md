# Service Mesh: interview questions

## What problem does this resource solve?

Understand the architecture and operating costs of adding a managed service-to-service data plane.

## How does Kubernetes implement the desired state?

A mesh typically combines workload identity, traffic policy, encryption, and telemetry through proxies or node-level data-plane components. It adds dependencies and can change retries, timeouts, and failure behavior.

## Which fields and commands would you inspect first?

Start with `identity; mTLS; traffic policy; gateways; telemetry; control-plane health` and use: ` kubectl config current-context; kubectl get pods -A; kubectl get events -A --sort-by=.metadata.creationTimestamp `

## What is a common failure mode?

Retries can amplify an outage and mesh failure can affect every request. Bound retries and timeouts and test control-plane or data-plane failure modes.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
