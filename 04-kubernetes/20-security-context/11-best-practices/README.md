# Security Context: best practices

- **Make the lifecycle explicit.** Pod-level settings can establish user, group, and filesystem behavior; container-level settings can set capabilities and privilege escalation. Admission policy, runtime, kernel, and volume driver behavior affect enforcement.
- **Use the fields intentionally.** Review `runAsNonRoot; runAsUser; runAsGroup; fsGroup; allowPrivilegeEscalation; capabilities; seccompProfile` and document non-default choices.
- **Make failure visible.** A Pod can fail to start when an image requires root or a mounted directory is not writable by its configured UID. Inspect events and correct image or volume ownership.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
