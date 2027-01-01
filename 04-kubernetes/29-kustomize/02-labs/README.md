# Kustomize: render and review lab

This exercise uses the Kustomize renderer integrated with `kubectl`; it does not require a cluster mutation.

## Exercise

1. Create a base directory with a small Deployment and Service manifest.
2. Add `base/kustomization.yaml` listing both resources.
3. Create `overlays/dev/kustomization.yaml` referencing the base and a narrow patch that changes replicas to two.
4. Render with `kubectl kustomize ./overlays/dev`.
5. Confirm the rendered Deployment selector still matches the Pod-template labels and that the Service still selects those Pods.
6. If a cluster is available, run `kubectl diff -k ./overlays/dev` and review every change before considering apply.

## Cleanup

Rendering creates no cluster objects. If you applied the overlay, delete only the resources from that overlay or its namespace.
