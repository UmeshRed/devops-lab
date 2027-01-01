# Istio: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
istioctl version; istioctl analyze -A; istioctl proxy-status; kubectl get gateways,virtualservices -A
```

## Topic-specific failure

A valid custom resource may still target the wrong host, subset, gateway, or namespace. Check analysis output and proxy config against the installed version and mode.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
