# Troubleshooting: Interview preparation

This section teaches troubleshooting for Interview preparation. Use the [module guide](../README.md) for the larger system model.

## Investigation sequence

1. Confirm target and scope.
2. Record the symptom and recent change.
3. Run `printf '%s\n' 'impact -> evidence -> mitigation -> verification -> learning'`; expected: prints a memory aid and changes no system state.
4. Check likely causes: Ask what changed, who is affected, what evidence supports the hypothesis, and how recovery will be verified.
5. Choose a reversible mitigation and verify user-visible behavior.

Separate observations from hypotheses in the incident record.
