# Git and GitHub

Git records project history as commits. GitHub hosts Git repositories and adds collaboration features such as pull requests, reviews, issues, and automation.

## ELI5: a shared project journal

Imagine a team keeping dated snapshots of a project. Each snapshot says what changed and why. Branches let people work on separate ideas; merging joins compatible histories.

```mermaid
gitGraph
  commit id: "starting point"
  branch feature
  commit id: "make a change"
  checkout main
  commit id: "another change"
  merge feature
```

## A safe daily loop

```bash
git status
git diff
git add README.md
git diff --cached
git commit -m "Explain the documentation change"
```

`status` shows tracked and untracked changes; `diff` reviews unstaged edits; `add` stages the named file; `diff --cached` reviews the staged patch; `commit -m` records it with a message. Review staged content before committing.

## The model

The working tree contains files, the index holds the proposed next snapshot, and commits form a directed history. A branch name points to one commit. A remote stores another copy of the history; `fetch` downloads remote changes, while `push` publishes local commits.

## Troubleshooting

If a push is rejected, fetch and inspect the remote history before integrating it. If an edit is missing from a commit, check `git status` and the staged diff. Avoid force-pushing shared branches unless the team has agreed to rewrite that history.

## Production and team practice

Use small reviewable commits, protect important branches, require useful review, exclude secrets, and make CI status visible. Never put a token or private key in a repository. Use signed commits only with the intended personal or organizational signing identity.

## Practice question

What is the difference between `git fetch` and `git pull`? Fetch downloads and updates remote-tracking references; pull also integrates the selected remote branch into the current branch.

## References

- [Pro Git book](https://git-scm.com/book/en/v2)
- [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub CLI manual](https://cli.github.com/manual/)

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
