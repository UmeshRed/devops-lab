# Istio

Configure service networking, identity, traffic policy, and telemetry with the installed Istio data plane and control plane.

## Mental model

Istio behavior depends on deployment mode and release. Sidecar and ambient modes have different data paths. Istio custom resources are reconciled by Istio components and must match installed CRDs.

Istio custom resources are served by installed CRDs. The control plane translates traffic policy into the installed data plane; sidecar and ambient deployments have different traffic paths and operational checks.

## First checks

```sh
istioctl version; istioctl analyze -A; istioctl proxy-status; kubectl get gateways,virtualservices -A
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A valid custom resource may still target the wrong host, subset, gateway, or namespace. Check analysis output and proxy config against the installed version and mode.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

Istio behavior depends on deployment mode and release. Sidecar and ambient modes have different data paths. Istio custom resources are reconciled by Istio components and must match installed CRDs.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Istio](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
