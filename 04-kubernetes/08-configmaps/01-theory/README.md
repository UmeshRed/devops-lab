# ConfigMaps: theory

Provide non-confidential application settings as keys and values or mounted files.

## Controller and resource model

A Pod can read ConfigMap values through environment variables or a volume. Environment values are fixed when the container starts; mounted files can update eventually, but the application must reload them.

The important API fields are `data; binaryData; envFrom; configMapKeyRef; volumes.configMap`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
