# Init containers: theory

Run ordered setup tasks to completion before application containers start.

## Controller and resource model

Init containers run sequentially before application containers. A failed init container is retried according to Pod restart behavior; the application does not start until every init container succeeds.

The important API fields are `spec.initContainers; command; volumeMounts; restartPolicy`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
