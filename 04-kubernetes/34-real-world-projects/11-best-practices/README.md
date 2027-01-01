# Real-world Projects: best practices

- **Make the lifecycle explicit.** A useful project has a clear request path, declarative environment setup, health signals, bounded resource use, and a tested recovery story. A Pod being Running is only one success signal.
- **Use the fields intentionally.** Review `Deployment; Service; ConfigMap; Secret reference; PVC; probes; policies; telemetry` and document non-default choices.
- **Make failure visible.** Projects often omit ownership, cleanup, network boundaries, and data recovery. Define those before adding optional tools or production-like complexity.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
