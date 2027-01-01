# Kustomize: theory

Compose plain Kubernetes manifests with bases, overlays, patches, generators, and transformations.

## Controller and resource model

A base describes common resources; overlays add environment-specific changes. Kustomize renders the final YAML before kubectl applies it, making rendered output review essential.

The important API fields are `kustomization.yaml; resources; patches; configMapGenerator; images; namespace`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
