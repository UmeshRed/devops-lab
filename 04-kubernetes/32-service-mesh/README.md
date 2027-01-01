# Service Mesh

Understand the architecture and operating costs of adding a managed service-to-service data plane.

## Mental model

The mesh implementation determines the resource schema and request path. Review identity, retries, timeouts, telemetry, and bypass behavior against its installed version.

A service mesh is an architecture implemented by a selected product, not a single Kubernetes core API. Identify its control plane, data plane, identity source, policy objects, and failure behavior before choosing manifests.

## First checks

```sh
kubectl config current-context; kubectl get pods -A; kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

Retries can amplify an outage and mesh failure can affect every request. Bound retries and timeouts and test control-plane or data-plane failure modes.

## Practice exercise

There is no universal mesh manifest. Follow the [implementation-aware lab](02-labs/README.md) in a disposable cluster that already has the selected mesh installed.

## Operational boundary

The mesh implementation determines the resource schema and request path. Review identity, retries, timeouts, telemetry, and bypass behavior against its installed version.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Service Mesh](14-references/README.md)
