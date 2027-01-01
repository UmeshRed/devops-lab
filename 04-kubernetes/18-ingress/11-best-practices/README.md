# Ingress: best practices

- **Make the lifecycle explicit.** An Ingress object describes host and path routing. A controller must implement the rules and provide an address. DNS, TLS, class selection, backend Service, and controller behavior all matter. For new advanced traffic features, evaluate Gateway API.
- **Use the fields intentionally.** Review `spec.ingressClassName; rules; pathType; backend.service; tls` and document non-default choices.
- **Make failure visible.** Creating an Ingress without a controller does not expose a route. A route with no endpoints often points to a Service selector or readiness issue.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
