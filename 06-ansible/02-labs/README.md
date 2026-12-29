# Labs: Ansible

This section teaches labs for Ansible. Use the [module guide](../README.md) for the larger system model.

## Goal

Perform a bounded, read-only check. Confirm the target context first.

Prerequisites: Ansible is installed on the control machine, and the command can run Python for the local connection.

## Steps

1. Run `ansible localhost -i localhost, -c local -m ping`.
2. Expected result: checks Ansible connectivity to localhost without SSH; this is not ICMP.
3. Record what it tells you and one thing it does not prove.

## Cleanup

This check creates no resources, so there is nothing to clean up. Use a disposable environment for any state-changing exercise.
