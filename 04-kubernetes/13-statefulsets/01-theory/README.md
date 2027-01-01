# StatefulSets: theory

Manage replicas with stable network identity and per-replica storage claims.

## Controller and resource model

A StatefulSet assigns stable ordinals and identities. A governing headless Service supplies stable DNS; volumeClaimTemplates create claims for each replica. StatefulSet identity does not provide database replication or consistency.

The important API fields are `spec.serviceName; spec.replicas; spec.volumeClaimTemplates; podManagementPolicy; updateStrategy`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
