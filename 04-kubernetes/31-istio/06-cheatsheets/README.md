# Istio: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `Gateway` |
| What drives or selects it? | ` VirtualService` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A valid custom resource may still target the wrong host, subset, gateway, or namespace. Check analysis output and proxy config against the installed version and mode. |

## Commands

```sh
istioctl version; istioctl analyze -A; istioctl proxy-status; kubectl get gateways,virtualservices -A
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
