# Kustomize: diagram

```mermaid
flowchart LR
  Base[Base resources] --> Build[Kustomize build]
  Overlay[Environment overlay and patches] --> Build
  Build --> Output[Rendered YAML]
  Output --> Diff[Review kubectl diff]
  Diff --> API[API server]
  API --> Controllers[Controllers reconcile objects]
```

The rendered output is the review artifact. Inspect names, namespaces, selectors, images, and patches before applying an overlay.
