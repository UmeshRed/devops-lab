# Pod examples

## One application container

The common shape is one container per Pod. A Deployment creates many replaceable Pods from the same template and manages changes over time. The Pod lesson's NGINX manifest is a standalone version of that container pattern.

## Two tightly coupled containers

A main application and a sidecar may share a volume and communicate over `localhost`. Both containers are scheduled together and share the Pod's lifetime. See [multi-container Pods](../../02-multi-container-pods/README.md) for when that pattern is justified.

Do not add a second container merely to avoid creating another workload. Separate applications often need independent scaling, rollout, security, or failure boundaries.

## One-off command Pod

For a disposable debug shell, a user can create an interactive Pod with an approved image, then remove it when finished. Prefer a purpose-built debug workflow and a restricted namespace in production; arbitrary debug images may contain tools or permissions unsuitable for a sensitive cluster.

## Pod versus Deployment

| Need | Better fit |
| --- | --- |
| Learn Pod fields or run a brief isolated check | Standalone Pod |
| Keep a stateless service at a replica count and roll out image changes | Deployment |
| Run a finite task to completion | Job |
| Run an agent on each eligible node | DaemonSet |

A direct Pod is not a lightweight Deployment. It has no replica controller to replace its object when it disappears.
