# Helm: best practices

- **Make the lifecycle explicit.** Helm renders templates with values, validates API interactions through the cluster, and records release revisions. A rendered manifest is the key review artifact; chart hooks and CRDs need special attention.
- **Use the fields intentionally.** Review `Chart.yaml; values.yaml; templates; dependencies; release revisions` and document non-default choices.
- **Make failure visible.** A successful render does not prove the cluster accepts every resource. Check CRDs, immutable fields, hooks, permissions, and the chart’s supported Kubernetes range.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
