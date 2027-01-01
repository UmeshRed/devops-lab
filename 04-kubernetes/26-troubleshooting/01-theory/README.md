# Troubleshooting: theory

Investigate Kubernetes failures by following evidence across scheduling, container state, networking, storage, and application dependencies.

## Controller and resource model

Start with the user symptom, identify the affected object, inspect status and events, then follow its references to controllers and dependencies. Change one variable after forming a testable hypothesis.

The important API fields are `conditions; events; ownerReferences; EndpointSlices; containerStatuses; PVC status`. Learn which component reads each field, what status it writes, and which dependent objects are created or selected.

## Boundary to remember

Kubernetes stores and reconciles API objects, while add-ons, network plugins, storage drivers, and applications implement parts of the behavior. Verify which component owns a behavior in the cluster you operate.

## Explain it back

Describe the desired state, the reconciler, the success signal, and one failure condition. Compare this resource with the nearest alternative and state why the lifecycle is different.
