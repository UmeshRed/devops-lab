# Labs: GitHub Actions

Run a harmless workflow on a test branch in a repository where Actions is enabled.

## Prerequisites

- A GitHub repository where you can push a test branch and open a pull request.
- GitHub Actions enabled for that repository.
- No secrets are needed for this example.

## Steps

1. Save the workflow from the [YAML lesson](../04-yaml/README.md) under `.github/workflows/verify.yml`.
2. Commit it on a test branch and open a pull request.
3. Expected result: the `checks` job appears and the echo step completes successfully.
4. Inspect the event, runner, permissions, and step log in the run summary.

## Cleanup

Close the test pull request and delete the test branch after the workflow finishes. Keep the workflow only if it suits the repository.
