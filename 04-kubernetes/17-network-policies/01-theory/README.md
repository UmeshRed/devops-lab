# Network Policies: theory

Declare allowed Pod ingress and egress when the installed network plugin enforces the API.

## Controller and resource model

Policies select Pods and add allowed traffic rules. Once a direction is isolated, traffic is limited to the union of matching allow rules. Enforcement and supported behavior depend on the CNI implementation.

The important API fields are `podSelector; policyTypes; ingress.from; egress.to; ports`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
