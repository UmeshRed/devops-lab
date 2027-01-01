# CKA Labs: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `contexts` |
| What drives or selects it? | ` namespaces` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A correct command sent to the wrong context or namespace can still change the wrong cluster. Verify context and scope before every mutation. |

## Commands

```sh
kubectl config current-context; kubectl get nodes; kubectl explain RESOURCE.spec; kubectl get events -A
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
