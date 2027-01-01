# Labels and selectors: theory

Classify objects with labels and select intended objects for controllers and traffic.

## Controller and resource model

A selector is a query over object labels. A controller selector defines its managed Pod set; a Service selector defines its backend set. These roles are separate and should not overlap accidentally.

The important API fields are `metadata.labels; spec.selector.matchLabels; matchExpressions`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
