# Troubleshooting: GitHub Actions

This section teaches troubleshooting for GitHub Actions. Use the [module guide](../README.md) for the larger system model.

## Investigation sequence

1. Confirm target and scope.
2. Record the symptom and recent change.
3. Run `git status`; expected: checks local files before workflow edits are committed; runs are viewed in GitHub.
4. Check likely causes: Check YAML path, event filters, branch filters, job conditions, permissions, and Actions availability.
5. Choose a reversible mitigation and verify user-visible behavior.

Separate observations from hypotheses in the incident record.
