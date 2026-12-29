# Troubleshooting: Linux

This section teaches troubleshooting for Linux. Use the [module guide](../README.md) for the larger system model.

## Investigation sequence

1. Confirm target and scope.
2. Record the symptom and recent change.
3. Run `id`; expected: prints the effective user and group identity.
4. Check likely causes: Check process identity, ownership, mode bits, ACLs, mount options, and security policy.
5. Choose a reversible mitigation and verify user-visible behavior.

Separate observations from hypotheses in the incident record.
