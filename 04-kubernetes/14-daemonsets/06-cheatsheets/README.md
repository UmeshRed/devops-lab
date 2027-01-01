# DaemonSets: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `spec.template` |
| What drives or selects it? | ` nodeSelector` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A missing Pod on a node may be caused by selectors, taints, resource pressure, or admission policy. Compare eligible nodes with actual DaemonSet Pods. |

## Commands

```sh
kubectl get daemonset -A; kubectl get pods -o wide -l app=agent; kubectl describe daemonset NAME -n NAMESPACE
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
