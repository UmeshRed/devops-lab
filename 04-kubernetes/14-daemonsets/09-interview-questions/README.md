# DaemonSets: interview questions

## What problem does this resource solve?

Run a Pod on each eligible node for node-level agents.

## How does Kubernetes implement the desired state?

The DaemonSet controller creates a Pod for every node matching its placement rules. Node selectors, affinity, and tolerations affect eligibility; DaemonSets often need elevated access, so review their privileges closely.

## Which fields and commands would you inspect first?

Start with `spec.template; nodeSelector; affinity; tolerations; updateStrategy` and use: ` kubectl get daemonset -A; kubectl get pods -o wide -l app=agent; kubectl describe daemonset NAME -n NAMESPACE `

## What is a common failure mode?

A missing Pod on a node may be caused by selectors, taints, resource pressure, or admission policy. Compare eligible nodes with actual DaemonSet Pods.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
