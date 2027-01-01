# Labels and selectors: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `metadata.labels` |
| What drives or selects it? | ` spec.selector.matchLabels` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A Service with no endpoints commonly has a selector mismatch, a wrong namespace, or Pods that are not ready. Compare selector and Pod labels. |

## Commands

```sh
kubectl get pods --show-labels; kubectl get pods -l app=web,track=stable; kubectl get endpointslices -A
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
