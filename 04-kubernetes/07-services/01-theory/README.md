# Services: theory

Give clients a stable virtual address for a changing set of Pods.

## Controller and resource model

A selector-based Service resolves matching Pods into EndpointSlices. ClusterIP is the usual in-cluster address; NodePort and LoadBalancer expose traffic through cluster and provider behavior.

The important API fields are `spec.type; spec.selector; spec.ports.port; targetPort; status`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
