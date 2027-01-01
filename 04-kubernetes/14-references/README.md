# Kubernetes references

Use upstream documentation for core Kubernetes behavior, and the documentation for the installed add-on or provider for implementation-specific fields. APIs and feature maturity change over time, so match references to the cluster version.

## Version and compatibility

- [Kubernetes releases](https://kubernetes.io/releases/) lists maintained release branches and patch releases.
- [Version skew policy](https://kubernetes.io/releases/version-skew-policy/) describes supported version relationships among cluster components and kubectl.
- Run `kubectl version` and `kubectl api-resources` to inspect the target cluster. Use `kubectl explain RESOURCE.spec` for the schema it serves.

## Core concepts and APIs

- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [Pods and lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Labels and selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Secrets good practices](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Observability](https://kubernetes.io/docs/concepts/cluster-administration/observability/)
- [Troubleshooting tasks](https://kubernetes.io/docs/tasks/debug/)

## Networking direction

Ingress remains a stable API, but upstream has frozen its development and recommends [Gateway API](https://gateway-api.sigs.k8s.io/) for new development. Existing Ingress resources remain supported; their behavior depends on an installed controller.

## Add-ons and ecosystem tools

- [Helm](https://helm.sh/docs/)
- [Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/)
- [cert-manager](https://cert-manager.io/docs/)
- [Istio](https://istio.io/latest/docs/)
- [Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)
- [Cluster Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler)
- [Certified Kubernetes Administrator](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)

For provider, CNI, CSI, metrics, certificate, and mesh behavior, confirm the documentation version matches what is actually installed. Avoid copying old manifests based only on a current upstream example.
