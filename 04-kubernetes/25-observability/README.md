# Observability

Use metrics, logs, traces, events, and health signals to understand workload behavior.

## Mental model

Kubernetes exposes object status and events, but application telemetry requires instrumentation and a collection pipeline. Probes control readiness or restart behavior; they are not service-level monitoring.

The fields to recognize are `conditions; events; metrics; logs; traces; startupProbe; readinessProbe; livenessProbe`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl describe pod POD; kubectl logs POD -c CONTAINER --since=10m; kubectl top pods -A
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

High-cardinality metric labels can overwhelm a metrics system. A liveness probe that fails during a dependency outage can trigger a restart storm.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

Kubernetes exposes object status and events, but application telemetry requires instrumentation and a collection pipeline. Probes control readiness or restart behavior; they are not service-level monitoring.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Observability](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
