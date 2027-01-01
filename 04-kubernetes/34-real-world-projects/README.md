# Real-world Projects

Combine workload, configuration, networking, storage, security, and operations into a deployable application.

## Mental model

A useful project has a clear request path, declarative environment setup, health signals, bounded resource use, and a tested recovery story. A Pod being Running is only one success signal.

A project combines multiple APIs and external dependencies. Define the request path, team ownership, data lifecycle, access boundary, and recovery evidence before choosing optional add-ons.

## First checks

```sh
kubectl apply -k ./; kubectl rollout status deployment/NAME -n NAMESPACE; kubectl get pods,svc,pvc -n NAMESPACE
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

Projects often omit ownership, cleanup, network boundaries, and data recovery. Define those before adding optional tools or production-like complexity.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

A useful project has a clear request path, declarative environment setup, health signals, bounded resource use, and a tested recovery story. A Pod being Running is only one success signal.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Real-world Projects](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
