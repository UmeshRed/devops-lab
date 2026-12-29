# DevOps Lab

DevOps Lab is a hands-on learning path for building, deploying, operating, and improving software systems. It is designed to take you from the command line basics to production engineering and site reliability practices.

The repository is growing one useful module at a time. Each link below points to content that exists today; upcoming subjects are listed separately so you can see where the path is headed.

## Learning path

Follow the modules in order. Each step builds on tools and ideas introduced earlier.

| Stage | What you will learn | Module |
| --- | --- | --- |
| 1. Work in a terminal | Linux files, processes, permissions, and command-line habits | [Linux](01-linux/README.md) |
| 2. Track and share changes | Git fundamentals and collaborative GitHub workflows | [Git and GitHub](02-git-github/README.md) |
| 3. Package applications | Images, containers, and repeatable local environments | [Docker](03-docker/README.md) |
| 4. Orchestrate workloads | Kubernetes workloads, configuration, storage, and operations | [Kubernetes](04-kubernetes/README.md) |
| 5. Define infrastructure | Reproducible infrastructure with Terraform | [Terraform](05-terraform/README.md) |
| 6. Configure systems | Repeatable server configuration with Ansible | [Ansible](06-ansible/README.md) |
| 7. Automate delivery | CI/CD with Jenkins and GitHub Actions | [Jenkins](07-jenkins/README.md) · [GitHub Actions](08-github-actions/README.md) |
| 8. Build cloud foundations | Core AWS services and cloud operations | [AWS](09-aws/README.md) |
| 9. Operate reliably | Monitoring, projects, and interview preparation | [Monitoring](10-monitoring/README.md) · [Projects](11-projects/README.md) · [Interview preparation](12-interview-preparation/README.md) |

## How to study

1. Read the module overview to understand the problem and the vocabulary.
2. Follow the examples in a disposable local environment.
3. Run the commands yourself and compare your results with the expected output.
4. Break one thing on purpose, inspect the symptoms, and practice recovering it.
5. Explain the design choice in your own words, including its trade-offs.

You do not need to know every tool before starting. Linux and Git are good first steps; the later modules revisit earlier ideas in larger systems.

## Module map

The current repository covers Linux, Git and GitHub, Docker, Kubernetes, Terraform, Ansible, Jenkins, GitHub Actions, AWS, monitoring, projects, and interview preparation. The Kubernetes module currently includes [Pods](04-kubernetes/01-pods/README.md), [multi-container Pods](04-kubernetes/02-multi-container-pods/README.md), [init containers](04-kubernetes/03-init-containers/README.md), [volumes](04-kubernetes/04-volumes/README.md), and [ConfigMaps](04-kubernetes/05-configmaps/README.md).

Future modules can extend the path into shell scripting, Python for DevOps, networking, security, system design, cheat sheets, roadmaps, and career guidance. New topics should be added when they can teach a complete, practical concept rather than as empty directories.

## What a useful lesson includes

Lessons should explain the idea in plain language before introducing the terminology, then connect it to a diagram and a working example. A hands-on exercise should state its prerequisites, commands, expected result, and cleanup steps. Troubleshooting guidance should connect symptoms to likely causes and show how to verify a fix.

Production guidance should cover when to use a tool, operational trade-offs, security, scaling, observability, and failure recovery. Examples should be safe to run, and version-sensitive behavior should be identified clearly.

## Repository conventions

- Number folders so the intended learning order is clear.
- Use lowercase names separated by hyphens.
- Put a teaching `README.md` in each topic directory.
- Keep examples small, runnable, and accompanied by expected results.
- Prefer diagrams and short explanations where they make a workflow easier to understand.

## Contributing

Improve an existing lesson or add a complete new one. Before opening a change, check that links point to real files, commands are copyable, YAML is explained, and labs include cleanup instructions. Avoid creating empty folders or placeholder pages.

## License

See [LICENSE](LICENSE) for the terms that apply to this repository.
