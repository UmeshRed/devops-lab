# Ingress: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `spec.ingressClassName` |
| What drives or selects it? | ` rules` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | Creating an Ingress without a controller does not expose a route. A route with no endpoints often points to a Service selector or readiness issue. |

## Commands

```sh
kubectl get ingress,ingressclass -A; kubectl describe ingress NAME -n NAMESPACE; kubectl get endpointslices -n NAMESPACE
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
