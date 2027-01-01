# Troubleshooting: best practices

- **Make the lifecycle explicit.** Start with the user symptom, identify the affected object, inspect status and events, then follow its references to controllers and dependencies. Change one variable after forming a testable hypothesis.
- **Use the fields intentionally.** Review `conditions; events; ownerReferences; EndpointSlices; containerStatuses; PVC status` and document non-default choices.
- **Make failure visible.** A restart count is not a diagnosis. Previous logs, termination reason, events, probes, resource pressure, and recent rollout changes establish the cause.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
