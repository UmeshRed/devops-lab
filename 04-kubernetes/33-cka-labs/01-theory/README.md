# CKA Labs: theory

Practice Kubernetes cluster administration tasks under time pressure in a disposable cluster.

## Controller and resource model

Strong exam practice depends on accurate context selection, efficient kubectl use, manifests, node operations, networking, storage, and evidence-driven troubleshooting. Confirm current exam objectives from the certifying organization.

The important API fields are `contexts; namespaces; nodes; workloads; Services; storage; RBAC; scheduling`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
