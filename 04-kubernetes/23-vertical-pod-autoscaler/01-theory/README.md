# Vertical Pod Autoscaler: theory

Recommend or adjust container resource requests using observed usage; VPA is an add-on, not a built-in controller.

## Controller and resource model

VPA needs its recommender and admission/update components installed. Modes determine whether it only recommends or changes requests, sometimes by recreating Pods. Compatibility with HPA and workload disruption must be evaluated.

The important API fields are `targetRef; updatePolicy.updateMode; resourcePolicy; status.recommendation`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
