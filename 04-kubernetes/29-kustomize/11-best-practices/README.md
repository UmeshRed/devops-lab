# Kustomize: best practices

- **Make the lifecycle explicit.** A base describes common resources; overlays add environment-specific changes. Kustomize renders the final YAML before kubectl applies it, making rendered output review essential.
- **Use the fields intentionally.** Review `kustomization.yaml; resources; patches; configMapGenerator; images; namespace` and document non-default choices.
- **Make failure visible.** A patch may alter selectors, container lists, or namespaces unexpectedly. Inspect rendered output and diff the target before applying.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
