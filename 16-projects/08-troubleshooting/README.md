# Troubleshooting: Projects

This section teaches troubleshooting for Projects. Use the [module guide](../README.md) for the larger system model.

## Investigation sequence

1. Confirm target and scope.
2. Record the symptom and recent change.
3. Run `git status`; expected: confirms the project tree before documenting or reviewing a milestone.
4. Check likely causes: Reproduce from a clean checkout and inspect prerequisites, environment assumptions, secrets, and external services.
5. Choose a reversible mitigation and verify user-visible behavior.

Separate observations from hypotheses in the incident record.
