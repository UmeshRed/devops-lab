# Network Policies: troubleshooting

## Follow this evidence path

1. Confirm context and namespace.
2. Read object status and conditions.
3. Read recent events on the object and its controller.
4. Inspect the dependent resource named in the spec.
5. If a container is involved, inspect current and previous logs.
6. Form one hypothesis and test it with one change.

```sh
kubectl get networkpolicy -A; kubectl describe networkpolicy NAME -n NAMESPACE; kubectl get pods --show-labels -n NAMESPACE
```

## Topic-specific failure

A policy object can be accepted without being enforced by the CNI. Test a permitted and denied flow from real Pods and verify DNS egress if required.

## Recovery check

After correcting the cause, wait for reconciliation and verify both the primary object and its dependents. Record the change and confirm that the user-visible behavior has recovered.
