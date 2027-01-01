# ReplicaSets: best practices

- **Make the lifecycle explicit.** The ReplicaSet controller compares desired replicas with selected Pods and creates or deletes Pods to close the gap. A Deployment owns ReplicaSets during rollout and rollback.
- **Use the fields intentionally.** Review `spec.replicas; spec.selector; spec.template; status.readyReplicas` and document non-default choices.
- **Make failure visible.** Manually changing a Deployment-owned ReplicaSet is temporary because the Deployment may reconcile from its Pod template. Change the Deployment instead.
- **Keep the blast radius small.** Scope permissions, selectors, namespaces, and resource references to the intended workload.
- **Test recovery.** Verify how the controller behaves after a failed reconcile, Pod replacement, or dependency interruption.
- **Avoid assumptions about add-ons.** Confirm network, storage, metrics, or custom controller behavior in the actual cluster.
