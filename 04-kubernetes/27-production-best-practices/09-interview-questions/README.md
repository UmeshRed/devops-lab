# Production Best Practices: interview questions

## What problem does this resource solve?

Combine availability, safe changes, security, capacity, observability, and recovery into an operational workload design.

## How does Kubernetes implement the desired state?

A reliable service needs enough replicas across meaningful failure domains, well-defined health, bounded resource use, safe rollout behavior, and tested recovery. Kubernetes objects alone do not guarantee application availability.

## Which fields and commands would you inspect first?

Start with `probes; topologySpreadConstraints; PDB; rollout strategy; resource requests; RBAC` and use: ` kubectl rollout status deployment/NAME -n NAMESPACE; kubectl get pdb -A; kubectl get events -A `

## What is a common failure mode?

A PodDisruptionBudget covers some voluntary disruptions, not node failures or application correctness. Replicas on one failure domain still share risk.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
