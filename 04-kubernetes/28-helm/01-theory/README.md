# Helm: theory

Package Kubernetes resources as charts and manage named releases with values and history.

## Controller and resource model

Helm renders templates with values, validates API interactions through the cluster, and records release revisions. A rendered manifest is the key review artifact; chart hooks and CRDs need special attention.

The important API fields are `Chart.yaml; values.yaml; templates; dependencies; release revisions`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
