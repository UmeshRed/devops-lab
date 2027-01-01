# Labels and selectors: interview questions

## What problem does this resource solve?

Classify objects with labels and select intended objects for controllers and traffic.

## How does Kubernetes implement the desired state?

A selector is a query over object labels. A controller selector defines its managed Pod set; a Service selector defines its backend set. These roles are separate and should not overlap accidentally.

## Which fields and commands would you inspect first?

Start with `metadata.labels; spec.selector.matchLabels; matchExpressions` and use: ` kubectl get pods --show-labels; kubectl get pods -l app=web,track=stable; kubectl get endpointslices -A `

## What is a common failure mode?

A Service with no endpoints commonly has a selector mismatch, a wrong namespace, or Pods that are not ready. Compare selector and Pod labels.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
