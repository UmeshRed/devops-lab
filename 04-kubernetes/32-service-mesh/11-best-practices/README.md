# Service Mesh: best practices

- **Make the lifecycle explicit.** A mesh typically combines workload identity, traffic policy, encryption, and telemetry through proxies or node-level data-plane components. It adds dependencies and can change retries, timeouts, and failure behavior.
- **Use the fields intentionally.** Review `identity; mTLS; traffic policy; gateways; telemetry; control-plane health` and document non-default choices.
- **Make failure visible.** Retries can amplify an outage and mesh failure can affect every request. Bound retries and timeouts and test control-plane or data-plane failure modes.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
