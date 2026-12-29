# Troubleshooting: Jenkins

This section teaches troubleshooting for Jenkins. Use the [module guide](../README.md) for the larger system model.

## Investigation sequence

1. Confirm target and scope.
2. Record the symptom and recent change.
3. Run `java -version`; expected: checks Java availability; Jenkins also needs its configured controller and agents.
4. Check likely causes: Inspect agent online state, label match, executor capacity, and queue reasons.
5. Choose a reversible mitigation and verify user-visible behavior.

Separate observations from hypotheses in the incident record.
