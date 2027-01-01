# Istio: examples

## Example: A valid custom resource may still target the wrong host, subset, gateway, or namespace. Check analysis output and proxy config against the installed version and mode.

Istio behavior depends on deployment mode and release. Sidecar and ambient modes have different data paths. Istio custom resources are reconciled by Istio components and must match installed CRDs.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `Gateway; VirtualService; DestinationRule; PeerAuthentication; AuthorizationPolicy`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `Gateway`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
