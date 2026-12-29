# Labs: AWS

This section teaches labs for AWS. Use the [module guide](../README.md) for the larger system model.

## Goal

Perform a bounded, read-only check. Confirm the target context first.

Prerequisite: AWS CLI is installed and has a configured identity. The command itself only asks STS to report the current caller.

## Steps

1. Run `aws sts get-caller-identity`.
2. Expected result: read-only check of the account and principal behind current credentials.
3. Record what it tells you and one thing it does not prove.

## Cleanup

This check creates no resources, so there is nothing to clean up. Use a disposable environment for any state-changing exercise.
