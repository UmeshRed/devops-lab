# Troubleshooting: Git and GitHub

This section teaches troubleshooting for Git and GitHub. Use the [module guide](../README.md) for the larger system model.

## Investigation sequence

1. Confirm target and scope.
2. Record the symptom and recent change.
3. Run `git status`; expected: shows branch, staged and unstaged edits, and untracked files.
4. Check likely causes: Fetch and inspect remote commits, then merge or rebase deliberately; do not overwrite shared history by reflex.
5. Choose a reversible mitigation and verify user-visible behavior.

Separate observations from hypotheses in the incident record.
