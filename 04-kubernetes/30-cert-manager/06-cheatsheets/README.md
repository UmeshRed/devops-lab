# cert-manager: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `Issuer` |
| What drives or selects it? | ` ClusterIssuer` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A certificate can remain not Ready because issuer credentials, DNS propagation, HTTP routing, or challenge permissions are wrong. Follow status and events down the resource chain. |

## Commands

```sh
kubectl get issuer,clusterissuer,certificate -A; kubectl describe certificate NAME -n NAMESPACE; kubectl get challenges,orders -A
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
