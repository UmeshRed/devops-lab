# Network Policies: best practices

- **Make the lifecycle explicit.** Policies select Pods and add allowed traffic rules. Once a direction is isolated, traffic is limited to the union of matching allow rules. Enforcement and supported behavior depend on the CNI implementation.
- **Use the fields intentionally.** Review `podSelector; policyTypes; ingress.from; egress.to; ports` and document non-default choices.
- **Make failure visible.** A policy object can be accepted without being enforced by the CNI. Test a permitted and denied flow from real Pods and verify DNS egress if required.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
