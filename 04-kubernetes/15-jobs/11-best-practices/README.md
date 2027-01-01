# Jobs: best practices

- **Make the lifecycle explicit.** A Job controller retries failed Pods according to backoff and completion settings. A process can finish successfully while its side effect was already performed; design work to tolerate duplicate attempts.
- **Use the fields intentionally.** Review `completions; parallelism; backoffLimit; activeDeadlineSeconds; ttlSecondsAfterFinished` and document non-default choices.
- **Make failure visible.** A Job with repeated failures may have a bad command, missing input, insufficient permissions, or a resource problem. Inspect Pod logs and Job events.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
