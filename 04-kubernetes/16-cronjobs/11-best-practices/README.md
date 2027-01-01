# CronJobs: best practices

- **Make the lifecycle explicit.** CronJob scheduling is approximate and can produce duplicate or missed runs. `concurrencyPolicy` governs only Jobs from the same CronJob. Set `timeZone` explicitly when wall-clock interpretation matters.
- **Use the fields intentionally.** Review `schedule; timeZone; concurrencyPolicy; startingDeadlineSeconds; successfulJobsHistoryLimit` and document non-default choices.
- **Make failure visible.** A schedule is not an exactly-once guarantee. Long jobs with Allow can overlap; Forbid skips a run while the previous one is active. Make the job idempotent.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
