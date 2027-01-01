# ConfigMaps: interview questions

## What problem does this resource solve?

Provide non-confidential application settings as keys and values or mounted files.

## How does Kubernetes implement the desired state?

A Pod can read ConfigMap values through environment variables or a volume. Environment values are fixed when the container starts; mounted files can update eventually, but the application must reload them.

## Which fields and commands would you inspect first?

Start with `data; binaryData; envFrom; configMapKeyRef; volumes.configMap` and use: ` kubectl get configmap -n NAMESPACE; kubectl describe configmap NAME; kubectl rollout restart deployment/NAME `

## What is a common failure mode?

A key mismatch can leave an environment variable unset or a file absent. Updating a ConfigMap does not automatically restart containers that consume environment variables.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
