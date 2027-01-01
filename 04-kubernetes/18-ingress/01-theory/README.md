# Ingress: theory

Route HTTP and HTTPS through an Ingress controller; the Ingress API is stable but frozen while Gateway API evolves.

## Controller and resource model

An Ingress object describes host and path routing. A controller must implement the rules and provide an address. DNS, TLS, class selection, backend Service, and controller behavior all matter. For new advanced traffic features, evaluate Gateway API.

The important API fields are `spec.ingressClassName; rules; pathType; backend.service; tls`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
