# Resource Management: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `resources.requests` |
| What drives or selects it? | ` resources.limits` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A Pod can be Pending when requests do not fit; a container can restart after OOM; CPU throttling may increase latency. Use events and metrics to distinguish them. |

## Commands

```sh
kubectl describe pod POD; kubectl top pods -n NAMESPACE; kubectl get resourcequota,limitrange -A
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
