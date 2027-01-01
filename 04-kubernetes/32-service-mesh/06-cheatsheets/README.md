# Service Mesh: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `identity` |
| What drives or selects it? | ` mTLS` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | Retries can amplify an outage and mesh failure can affect every request. Bound retries and timeouts and test control-plane or data-plane failure modes. |

## Commands

```sh
kubectl config current-context; kubectl get pods -A; kubectl get events -A --sort-by=.metadata.creationTimestamp
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
