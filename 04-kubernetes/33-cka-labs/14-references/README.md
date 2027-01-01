# CKA Labs: references

## Official documentation

- [Certified Kubernetes Administrator exam information](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)

## Version and implementation checks

The Kubernetes API server version, enabled APIs, and installed add-ons determine what a cluster accepts. Check `kubectl version`, `kubectl api-resources`, and the installed CRD or controller documentation before using version-sensitive fields. Provider, CNI, CSI, Helm, cert-manager, and service-mesh behavior may not be part of the Kubernetes core API.

## Reference hygiene

Use the official resource documentation for semantics, and the installed implementation’s docs for provider-specific parameters. Avoid copying old blog manifests when the API schema has changed.
