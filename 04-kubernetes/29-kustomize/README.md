# Kustomize

Compose plain Kubernetes manifests with bases, overlays, patches, generators, and transformations.

## Mental model

The final rendered YAML is the review artifact. A patch can replace list items or change selectors, so compare the complete output with the intended environment.

The fields to recognize are `kustomization.yaml; resources; patches; configMapGenerator; images; namespace`. Kustomize builds manifests locally from bases and overlays. The API server only sees rendered resources after they are applied; review that output rather than treating the source overlay as the final object.

## First checks

```sh
kubectl kustomize ./overlays/dev; kubectl diff -k ./overlays/dev
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A patch may alter selectors, container lists, or namespaces unexpectedly. Inspect rendered output and diff the target before applying.

## Practice exercise

Use the [local render lab](02-labs/README.md) to build a base and overlay, then inspect the rendered manifest and `kubectl diff`. No cluster mutation is needed for this exercise.

## Operational boundary

The final rendered YAML is the review artifact. A patch can replace list items or change selectors, so compare the complete output with the intended environment.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Kustomize](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
