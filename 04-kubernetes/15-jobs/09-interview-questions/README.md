# Jobs: interview questions

## What problem does this resource solve?

Run finite work until the required number of Pods completes successfully.

## How does Kubernetes implement the desired state?

A Job controller retries failed Pods according to backoff and completion settings. A process can finish successfully while its side effect was already performed; design work to tolerate duplicate attempts.

## Which fields and commands would you inspect first?

Start with `completions; parallelism; backoffLimit; activeDeadlineSeconds; ttlSecondsAfterFinished` and use: ` kubectl get jobs,pods -n NAMESPACE; kubectl describe job NAME -n NAMESPACE; kubectl logs job/NAME -n NAMESPACE `

## What is a common failure mode?

A Job with repeated failures may have a bad command, missing input, insufficient permissions, or a resource problem. Inspect Pod logs and Job events.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
