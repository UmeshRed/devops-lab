# RBAC: interview questions

## What problem does this resource solve?

Grant Kubernetes API permissions to users, groups, and service accounts with least privilege.

## How does Kubernetes implement the desired state?

A Role grants verbs on resources inside one namespace. A ClusterRole can describe cluster-scoped or reusable permissions. Bindings attach those permissions to subjects; a ClusterRoleBinding is cluster-wide.

## Which fields and commands would you inspect first?

Start with `rules.apiGroups; resources; verbs; RoleBinding.subjects; roleRef` and use: ` kubectl auth can-i list pods --as=system:serviceaccount:TEAM:reader -n TEAM; kubectl get roles,rolebindings -n NAMESPACE `

## What is a common failure mode?

Granting list or watch on Secrets exposes their contents. Broad wildcards and ClusterRoleBindings often exceed the workload’s needs.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
