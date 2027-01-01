# Kustomize: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `kustomization.yaml` |
| What drives or selects it? | ` resources` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A patch may alter selectors, container lists, or namespaces unexpectedly. Inspect rendered output and diff the target before applying. |

## Commands

```sh
kubectl kustomize ./overlays/dev; kubectl diff -k ./overlays/dev
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
