# Kustomize: examples

## Example: A patch may alter selectors, container lists, or namespaces unexpectedly. Inspect rendered output and diff the target before applying.

A base describes common resources; overlays add environment-specific changes. Kustomize renders the final YAML before kubectl applies it, making rendered output review essential.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `kustomization.yaml; resources; patches; configMapGenerator; images; namespace`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `kustomization.yaml`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
