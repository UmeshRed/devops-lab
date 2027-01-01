# StatefulSets

Manage replicas with stable network identity and per-replica storage claims.

## Mental model

A StatefulSet assigns stable ordinals and identities. A governing headless Service supplies stable DNS; volumeClaimTemplates create claims for each replica. StatefulSet identity does not provide database replication or consistency.

The fields to recognize are `spec.serviceName; spec.replicas; spec.volumeClaimTemplates; podManagementPolicy; updateStrategy`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl get statefulset,pods,pvc -n NAMESPACE; kubectl describe statefulset NAME; kubectl rollout status statefulset/NAME
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A Pod may remain Pending because its per-replica claim cannot provision or bind. Ordered rollout can wait on a Pod that never becomes Ready.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

A StatefulSet assigns stable ordinals and identities. A governing headless Service supplies stable DNS; volumeClaimTemplates create claims for each replica. StatefulSet identity does not provide database replication or consistency.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [StatefulSets](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
