# Helm: YAML and API fields

The stable API group for this topic is `Helm CLI/chart API; external tool`. Confirm the API is served by the target cluster with `kubectl api-resources` and inspect schema help with `kubectl explain`.

## Field map

| Field | Role |
| --- | --- |
| `Chart.yaml` | Core declaration or identity for this resource. |
| ` values.yaml` | Controls a key relationship, policy, or lifecycle choice. |
| `status` | Read-only report of reconciliation and observed state. |

## Validate before apply

```sh
kubectl explain KIND.spec
kubectl diff -f FILE.yaml
kubectl apply --dry-run=server -f FILE.yaml
```

Do not copy a manifest without checking namespace, selectors, ownership, and referenced resources. For CRDs and add-ons, use the schema from the installed version rather than assuming the upstream latest schema is present.
