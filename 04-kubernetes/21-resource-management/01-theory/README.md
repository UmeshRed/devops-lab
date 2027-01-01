# Resource Management: theory

Set scheduling requests and runtime limits, then use quotas and observed behavior to manage capacity.

## Controller and resource model

The scheduler places Pods using requests. CPU limits can throttle; memory above a limit can lead to an OOM kill. Namespace quotas and limit ranges constrain aggregate or per-object declarations.

The important API fields are `resources.requests; resources.limits; ResourceQuota; LimitRange; QoS class`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
