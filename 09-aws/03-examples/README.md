# Examples: AWS

This section teaches examples for AWS. Use the [module guide](../README.md) for the larger system model.

## Scenario

A workload assumes a role to read one storage bucket without keeping long-lived keys.

## Small inspection example

Run `aws sts get-caller-identity` to read-only check of the account and principal behind current credentials. This is one piece of evidence, not a complete health check. Review the command's target and permissions before using it in an operational workflow.
