# Services: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `spec.type` |
| What drives or selects it? | ` spec.selector` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | If the Service exists but has no ready endpoints, check labels, namespace, Pod readiness, and named or numeric targetPort values. |

## Commands

```sh
kubectl get svc,endpointslices -A; kubectl describe svc SERVICE; kubectl port-forward service/SERVICE 8080:80
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
