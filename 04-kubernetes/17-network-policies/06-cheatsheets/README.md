# Network Policies: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `podSelector` |
| What drives or selects it? | ` policyTypes` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A policy object can be accepted without being enforced by the CNI. Test a permitted and denied flow from real Pods and verify DNS egress if required. |

## Commands

```sh
kubectl get networkpolicy -A; kubectl describe networkpolicy NAME -n NAMESPACE; kubectl get pods --show-labels -n NAMESPACE
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
