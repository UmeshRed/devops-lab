# YAML: GitHub Actions

Save this workflow as `.github/workflows/verify.yml` in a test repository:

```yaml
name: verify
on:
  pull_request:
permissions:
  contents: read
jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Workflow started; add project checks here"
```

`on` selects the event, `permissions` limits the built-in token, and `jobs.checks` names a job assigned to a GitHub-hosted runner. Steps run in order. The echo step demonstrates a green job; it does not verify application code. Replace it with the repository's actual checks before treating the workflow as a quality gate.
