# Init containers: interview questions

## What problem does this resource solve?

Run ordered setup tasks to completion before application containers start.

## How does Kubernetes implement the desired state?

Init containers run sequentially before application containers. A failed init container is retried according to Pod restart behavior; the application does not start until every init container succeeds.

## Which fields and commands would you inspect first?

Start with `spec.initContainers; command; volumeMounts; restartPolicy` and use: ` kubectl get pod POD -w; kubectl describe pod POD; kubectl logs POD -c INIT --previous `

## What is a common failure mode?

A Pod stuck at Init often has a failing command, image pull error, or volume permission problem. Check init-container events and logs before restarting the Pod.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
