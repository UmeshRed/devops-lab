# Troubleshooting: Terraform

This section teaches troubleshooting for Terraform. Use the [module guide](../README.md) for the larger system model.

## Investigation sequence

1. Confirm target and scope.
2. Record the symptom and recent change.
3. Run `terraform plan`; expected: previews changes; run inside a directory with configuration and review before applying.
4. Check likely causes: Inspect the planned attribute diff, provider behavior, and state address before approving replacement.
5. Choose a reversible mitigation and verify user-visible behavior.

Separate observations from hypotheses in the incident record.
