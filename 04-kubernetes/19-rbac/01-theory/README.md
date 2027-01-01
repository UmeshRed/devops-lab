# RBAC: theory

Grant Kubernetes API permissions to users, groups, and service accounts with least privilege.

## Controller and resource model

A Role grants verbs on resources inside one namespace. A ClusterRole can describe cluster-scoped or reusable permissions. Bindings attach those permissions to subjects; a ClusterRoleBinding is cluster-wide.

The important API fields are `rules.apiGroups; resources; verbs; RoleBinding.subjects; roleRef`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
