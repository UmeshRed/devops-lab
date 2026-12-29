# Troubleshooting: Ansible

This section teaches troubleshooting for Ansible. Use the [module guide](../README.md) for the larger system model.

## Investigation sequence

1. Confirm target and scope.
2. Record the symptom and recent change.
3. Run `ansible localhost -i localhost, -c local -m ping`; expected: checks Ansible connectivity to localhost without SSH; this is not ICMP.
4. Check likely causes: Check name resolution, SSH identity, host key policy, network path, and privilege escalation.
5. Choose a reversible mitigation and verify user-visible behavior.

Separate observations from hypotheses in the incident record.
