# Labels and selectors: best practices

- **Make the lifecycle explicit.** A selector is a query over object labels. A controller selector defines its managed Pod set; a Service selector defines its backend set. These roles are separate and should not overlap accidentally.
- **Use the fields intentionally.** Review `metadata.labels; spec.selector.matchLabels; matchExpressions` and document non-default choices.
- **Make failure visible.** A Service with no endpoints commonly has a selector mismatch, a wrong namespace, or Pods that are not ready. Compare selector and Pod labels.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
