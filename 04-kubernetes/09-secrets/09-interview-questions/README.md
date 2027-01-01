# Secrets: interview questions

## What problem does this resource solve?

Provide sensitive values to workloads with scoped access and protected storage.

## How does Kubernetes implement the desired state?

Secret data is base64-encoded by the API representation; encoding is not confidentiality. Access depends on RBAC, etcd encryption configuration, node and process security, and which containers receive the value.

## Which fields and commands would you inspect first?

Start with `type; data; stringData; secretKeyRef; volumes.secret` and use: ` kubectl describe secret NAME -n NAMESPACE; kubectl auth can-i get secrets -n NAMESPACE; kubectl get events -n NAMESPACE `

## What is a common failure mode?

A Secret manifest in Git is readable by repository users even when its data is base64. Do not print decoded values; restrict mounts and RBAC.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
