# Troubleshooting: AWS

This section teaches troubleshooting for AWS. Use the [module guide](../README.md) for the larger system model.

## Investigation sequence

1. Confirm target and scope.
2. Record the symptom and recent change.
3. Run `aws sts get-caller-identity`; expected: read-only check of the account and principal behind current credentials.
4. Check likely causes: Inspect identity and resource policies, permission boundaries, session policies, organization controls, and action/resource.
5. Choose a reversible mitigation and verify user-visible behavior.

Separate observations from hypotheses in the incident record.
