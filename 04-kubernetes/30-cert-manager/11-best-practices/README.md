# cert-manager: best practices

- **Make the lifecycle explicit.** cert-manager is an add-on controller. A Certificate references an Issuer or ClusterIssuer; ACME flows can create Orders and Challenges that depend on DNS or HTTP reachability.
- **Use the fields intentionally.** Review `Issuer; ClusterIssuer; Certificate; CertificateRequest; Order; Challenge` and document non-default choices.
- **Make failure visible.** A certificate can remain not Ready because issuer credentials, DNS propagation, HTTP routing, or challenge permissions are wrong. Follow status and events down the resource chain.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
