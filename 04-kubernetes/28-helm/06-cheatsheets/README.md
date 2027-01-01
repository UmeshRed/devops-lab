# Helm: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `Chart.yaml` |
| What drives or selects it? | ` values.yaml` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A successful render does not prove the cluster accepts every resource. Check CRDs, immutable fields, hooks, permissions, and the chart’s supported Kubernetes range. |

## Commands

```sh
helm lint ./chart; helm template RELEASE ./chart -f values.yaml; helm history RELEASE -n NAMESPACE
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
