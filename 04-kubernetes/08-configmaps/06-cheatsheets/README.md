# ConfigMaps: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `data` |
| What drives or selects it? | ` binaryData` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A key mismatch can leave an environment variable unset or a file absent. Updating a ConfigMap does not automatically restart containers that consume environment variables. |

## Commands

```sh
kubectl get configmap -n NAMESPACE; kubectl describe configmap NAME; kubectl rollout restart deployment/NAME
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
