# Istio: interview questions

## What problem does this resource solve?

Configure service networking, identity, traffic policy, and telemetry with the installed Istio data plane and control plane.

## How does Kubernetes implement the desired state?

Istio behavior depends on deployment mode and release. Sidecar and ambient modes have different data paths. Istio custom resources are reconciled by Istio components and must match installed CRDs.

## Which fields and commands would you inspect first?

Start with `Gateway; VirtualService; DestinationRule; PeerAuthentication; AuthorizationPolicy` and use: ` istioctl version; istioctl analyze -A; istioctl proxy-status; kubectl get gateways,virtualservices -A `

## What is a common failure mode?

A valid custom resource may still target the wrong host, subset, gateway, or namespace. Check analysis output and proxy config against the installed version and mode.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
