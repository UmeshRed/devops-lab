# Real-world Projects: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `Deployment` |
| What drives or selects it? | ` Service` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | Projects often omit ownership, cleanup, network boundaries, and data recovery. Define those before adding optional tools or production-like complexity. |

## Commands

```sh
kubectl apply -k ./; kubectl rollout status deployment/NAME -n NAMESPACE; kubectl get pods,svc,pvc -n NAMESPACE
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
