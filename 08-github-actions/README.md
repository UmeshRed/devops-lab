# GitHub Actions

GitHub Actions runs automated workflows in response to repository events or schedules. A workflow is YAML that defines jobs, and each job contains ordered steps on a runner.

## ELI5: a checklist triggered by an event

When a pull request opens, a workflow can start a clean worker, check out the proposed code, and run the project's checks. The result appears beside the change so reviewers can see whether it passed.

```mermaid
flowchart LR
  Event[Push, pull request, or schedule] --> Workflow[Workflow YAML]
  Workflow --> Jobs[Jobs and dependencies]
  Jobs --> Runner[Hosted or self-hosted runner]
  Runner --> Steps[Actions and shell commands]
  Steps --> Result[Checks, artifacts, or deployment]
```

## Minimal workflow

Save under `.github/workflows/verify.yml`:

```yaml
name: verify
on:
  pull_request:
jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Workflow started; add your project's checks here"
```

This workflow validates structure and prints a message, not the software itself. Pin third-party actions to a reviewed immutable commit SHA in security-sensitive repositories.

## Debugging

Check the event filters, job condition, runner labels, step exit code, and permission scope. A skipped job can be caused by a condition rather than a failure. Re-run only after understanding the failure and whether the task is safe to repeat.

## Production guidance

Grant `GITHUB_TOKEN` only the permissions a job needs, protect deployment environments, store secrets in approved secret storage, and avoid exposing secrets to untrusted pull-request code. Use concurrency controls to prevent stale deploys from racing.

## Practice question

What is the difference between a job and a step? Jobs run on runners and may depend on other jobs; steps execute sequentially inside one job.

## References

- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [Workflow syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions)
- [Secure use reference](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)

## Numbered learning sections

| Section |
| --- |
| [Theory](01-theory/README.md) |
| [Labs](02-labs/README.md) |
| [Examples](03-examples/README.md) |
| [YAML](04-yaml/README.md) |
| [Commands](05-commands/README.md) |
| [Cheat sheets](06-cheatsheets/README.md) |
| [Common errors](07-common-errors/README.md) |
| [Troubleshooting](08-troubleshooting/README.md) |
| [Interview questions](09-interview-questions/README.md) |
| [Real-world](10-real-world/README.md) |
| [Best practices](11-best-practices/README.md) |
| [Production](12-production/README.md) |
| [Diagrams](13-diagrams/README.md) |
| [References](14-references/README.md) |
