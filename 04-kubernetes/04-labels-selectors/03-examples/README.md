# Labels and selectors: examples

## Example: A Service with no endpoints commonly has a selector mismatch, a wrong namespace, or Pods that are not ready. Compare selector and Pod labels.

A selector is a query over object labels. A controller selector defines its managed Pod set; a Service selector defines its backend set. These roles are separate and should not overlap accidentally.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `metadata.labels; spec.selector.matchLabels; matchExpressions`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `metadata.labels`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
