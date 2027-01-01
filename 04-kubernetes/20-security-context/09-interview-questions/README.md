# Security Context: interview questions

## What problem does this resource solve?

Set process identity and Linux security controls at Pod and container scope.

## How does Kubernetes implement the desired state?

Pod-level settings can establish user, group, and filesystem behavior; container-level settings can set capabilities and privilege escalation. Admission policy, runtime, kernel, and volume driver behavior affect enforcement.

## Which fields and commands would you inspect first?

Start with `runAsNonRoot; runAsUser; runAsGroup; fsGroup; allowPrivilegeEscalation; capabilities; seccompProfile` and use: ` kubectl get pod POD -o yaml; kubectl exec POD -c CONTAINER -- id; kubectl describe pod POD `

## What is a common failure mode?

A Pod can fail to start when an image requires root or a mounted directory is not writable by its configured UID. Inspect events and correct image or volume ownership.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
