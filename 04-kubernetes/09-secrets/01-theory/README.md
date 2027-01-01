# Secrets: theory

Provide sensitive values to workloads with scoped access and protected storage.

## Controller and resource model

Secret data is base64-encoded by the API representation; encoding is not confidentiality. Access depends on RBAC, etcd encryption configuration, node and process security, and which containers receive the value.

The important API fields are `type; data; stringData; secretKeyRef; volumes.secret`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
