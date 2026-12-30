# DevOps Lab

DevOps Lab is a practical learning path for building, shipping, and operating software. It aims to take a learner from command-line foundations to production engineering and site reliability work.

The curriculum is being built as complete lessons. A folder or short overview does not mean that its labs, examples, troubleshooting, or production guidance are finished. This roadmap makes the planned order and current depth visible without sending learners to empty pages.

## Learning path

| Order | Subject | Current location and progress |
| --- | --- | --- |
| 01 | Linux | [Module guide](01-linux/README.md) teaches the operating-system mental model and safe first checks. |
| 02 | Git and GitHub | [Module guide](02-git-github/README.md) teaches the history model and a reviewable daily workflow. |
| 03 | Docker | [Module guide](03-docker/README.md) explains images, containers, persistence, and safe first commands. |
| 04 | Kubernetes | [Module guide](04-kubernetes/README.md) links all 34 numbered topic chapters, each with a 14-part learning section structure. |
| 05 | Terraform | [Module guide](05-terraform/README.md) explains plan, state, providers, and safe change review. |
| 06 | Ansible | [Module guide](06-ansible/README.md) teaches inventory, playbooks, modules, and idempotence. |
| 07 | Jenkins | [Module guide](07-jenkins/README.md) explains controllers, agents, pipelines, and credential boundaries. |
| 08 | GitHub Actions | [Module guide](08-github-actions/README.md) explains event-driven workflows, jobs, runners, and permissions. |
| 09 | AWS | [Module guide](09-aws/README.md) introduces identity, networking, cloud building blocks, and cost. |
| 10 | Monitoring | [Module guide](10-monitoring/README.md) connects metrics, logs, traces, alerting, and service objectives. |
| 11 | Shell scripting | Planned; not yet created. |
| 12 | Python for DevOps | Planned; not yet created. |
| 13 | Networking | Planned; not yet created. |
| 14 | Security | Planned; not yet created. |
| 15 | System design | Planned; not yet created. |
| 16 | Projects | [Module guide](16-projects/README.md) introduces an end-to-end capstone and project-quality checks. |
| 17 | Interview preparation | [Module guide](17-interview-preparation/README.md) teaches a scenario-answer structure and practice areas. |
| 18 | Cheat sheets | Planned; not yet created. |
| 19 | Roadmaps | Planned; not yet created. |
| 20 | Career guides | Planned; not yet created. |
| 99 | Resources | Planned; not yet created. |

## Kubernetes sequence

Learn how a container becomes a running workload, then how workloads communicate, store data, and operate reliably:

1. [Pods](04-kubernetes/01-pods/README.md)
2. [Multi-container Pods](04-kubernetes/02-multi-container-pods/README.md)
3. [Init containers](04-kubernetes/03-init-containers/README.md)
4. [Labels and selectors](04-kubernetes/04-labels-selectors/README.md)
5. [ReplicaSets](04-kubernetes/05-replicasets/README.md)
6. [Deployments](04-kubernetes/06-deployments/README.md)
7. [Services](04-kubernetes/07-services/README.md)
8. [ConfigMaps](04-kubernetes/08-configmaps/README.md)
9. [Secrets](04-kubernetes/09-secrets/README.md)
10. [Volumes](04-kubernetes/10-volumes/README.md)
11. [Persistent Volumes](04-kubernetes/11-persistent-volumes/README.md)
12. [Storage Classes](04-kubernetes/12-storage-classes/README.md)
13. [StatefulSets](04-kubernetes/13-statefulsets/README.md)
14. [DaemonSets](04-kubernetes/14-daemonsets/README.md)
15. [Jobs](04-kubernetes/15-jobs/README.md)
16. [CronJobs](04-kubernetes/16-cronjobs/README.md)
17. [Network Policies](04-kubernetes/17-network-policies/README.md)
18. [Ingress](04-kubernetes/18-ingress/README.md)
19. [RBAC](04-kubernetes/19-rbac/README.md)
20. [Security Context](04-kubernetes/20-security-context/README.md)
21. [Resource Management](04-kubernetes/21-resource-management/README.md)
22. [Horizontal Pod Autoscaler](04-kubernetes/22-horizontal-pod-autoscaler/README.md)
23. [Vertical Pod Autoscaler](04-kubernetes/23-vertical-pod-autoscaler/README.md)
24. [Cluster Autoscaler](04-kubernetes/24-cluster-autoscaler/README.md)
25. [Observability](04-kubernetes/25-observability/README.md)
26. [Troubleshooting](04-kubernetes/26-troubleshooting/README.md)
27. [Production Best Practices](04-kubernetes/27-production-best-practices/README.md)
28. [Helm](04-kubernetes/28-helm/README.md)
29. [Kustomize](04-kubernetes/29-kustomize/README.md)
30. [cert-manager](04-kubernetes/30-cert-manager/README.md)
31. [Istio](04-kubernetes/31-istio/README.md)
32. [Service Mesh](04-kubernetes/32-service-mesh/README.md)
33. [CKA Labs](04-kubernetes/33-cka-labs/README.md)
34. [Real-world Projects](04-kubernetes/34-real-world-projects/README.md)

Each topic folder includes theory, labs, examples, YAML, commands, troubleshooting, production guidance, diagrams, and references.

## How to study a lesson

1. Read the plain-language explanation and diagram before copying commands.
2. Check the current cluster or machine context before making changes.
3. Run the lab and compare what you observe with its expected result.
4. Inspect one failure using the commands in the troubleshooting section.
5. Clean up resources and explain the trade-offs in your own words.

## What complete lessons should include

A topic should explain the problem and concept, show the components and workflow, and include runnable examples with explained YAML or code. Labs should name prerequisites, expected output, and cleanup. Troubleshooting should connect symptoms to causes and checks. Production guidance should cover security, capacity, availability, observability, recovery, and alternatives.

## Repository conventions

- Number directories to show learning order.
- Use lowercase names separated by hyphens.
- Give each created directory a useful `README.md`.
- Prefer small runnable examples and diagrams that clarify a workflow.
- Keep new work local while a planned batch is being built; commit the reviewed batch once it is ready.

## License

See [LICENSE](LICENSE) for the terms that apply to this repository.
