# Real-world Projects: theory

Combine workload, configuration, networking, storage, security, and operations into a deployable application.

## Controller and resource model

A useful project has a clear request path, declarative environment setup, health signals, bounded resource use, and a tested recovery story. A Pod being Running is only one success signal.

The important API fields are `Deployment; Service; ConfigMap; Secret reference; PVC; probes; policies; telemetry`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
