# Kustomize: interview questions

## What problem does this resource solve?

Compose plain Kubernetes manifests with bases, overlays, patches, generators, and transformations.

## How does Kubernetes implement the desired state?

A base describes common resources; overlays add environment-specific changes. Kustomize renders the final YAML before kubectl applies it, making rendered output review essential.

## Which fields and commands would you inspect first?

Start with `kustomization.yaml; resources; patches; configMapGenerator; images; namespace` and use: ` kubectl kustomize ./overlays/dev; kubectl diff -k ./overlays/dev `

## What is a common failure mode?

A patch may alter selectors, container lists, or namespaces unexpectedly. Inspect rendered output and diff the target before applying.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
