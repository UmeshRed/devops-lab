# Network Policies

Declare allowed Pod ingress and egress when the installed network plugin enforces the API.

## Mental model

Policies select Pods and add allowed traffic rules. Once a direction is isolated, traffic is limited to the union of matching allow rules. Enforcement and supported behavior depend on the CNI implementation.

The fields to recognize are `podSelector; policyTypes; ingress.from; egress.to; ports`. The resource’s desired state is stored in the API; status and events show what the responsible controller has observed. Some behavior also depends on a provider, add-on, or application.

## First checks

```sh
kubectl get networkpolicy -A; kubectl describe networkpolicy NAME -n NAMESPACE; kubectl get pods --show-labels -n NAMESPACE
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A policy object can be accepted without being enforced by the CNI. Test a permitted and denied flow from real Pods and verify DNS egress if required.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

Policies select Pods and add allowed traffic rules. Once a direction is isolated, traffic is limited to the union of matching allow rules. Enforcement and supported behavior depend on the CNI implementation.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Network Policies](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
