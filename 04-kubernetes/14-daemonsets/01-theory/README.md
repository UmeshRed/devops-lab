# DaemonSets: theory

Run a Pod on each eligible node for node-level agents.

## Controller and resource model

The DaemonSet controller creates a Pod for every node matching its placement rules. Node selectors, affinity, and tolerations affect eligibility; DaemonSets often need elevated access, so review their privileges closely.

The important API fields are `spec.template; nodeSelector; affinity; tolerations; updateStrategy`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
