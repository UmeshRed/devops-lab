# Cluster Autoscaler: interview questions

## What problem does this resource solve?

Adjust node-group capacity when Pods cannot schedule or nodes are safely underused.

## How does Kubernetes implement the desired state?

Cluster Autoscaler integrates with a supported cloud or infrastructure node group. It responds to unschedulable Pods and scale-down candidates, subject to constraints such as PDBs, local storage, affinity, and provider limits.

## Which fields and commands would you inspect first?

Start with `node group min/max; scale-up; scale-down; expander; Pod scheduling constraints` and use: ` kubectl get nodes; kubectl describe pod POD; kubectl get events -A --sort-by=.metadata.creationTimestamp `

## What is a common failure mode?

Adding nodes cannot fix a selector, taint, quota, topology, or storage constraint that the new nodes also fail. Read the scheduler’s exact reason first.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
