# Services: best practices

- **Make the lifecycle explicit.** A selector-based Service resolves matching Pods into EndpointSlices. ClusterIP is the usual in-cluster address; NodePort and LoadBalancer expose traffic through cluster and provider behavior.
- **Use the fields intentionally.** Review `spec.type; spec.selector; spec.ports.port; targetPort; status` and document non-default choices.
- **Make failure visible.** If the Service exists but has no ready endpoints, check labels, namespace, Pod readiness, and named or numeric targetPort values.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
