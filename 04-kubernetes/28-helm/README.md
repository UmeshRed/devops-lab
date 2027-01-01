# Helm

Package Kubernetes resources as charts and manage named releases with values and history.

## Mental model

Helm renders templates with values, validates API interactions through the cluster, and records release revisions. A rendered manifest is the key review artifact; chart hooks and CRDs need special attention.

Chart metadata and values feed Helm rendering. The cluster receives the rendered Kubernetes resources, while Helm keeps release history separately. Chart hooks and CRDs have distinct lifecycle behavior.

## First checks

```sh
helm lint ./chart; helm template RELEASE ./chart -f values.yaml; helm history RELEASE -n NAMESPACE
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A successful render does not prove the cluster accepts every resource. Check CRDs, immutable fields, hooks, permissions, and the chart’s supported Kubernetes range.

## Practice exercise

Use the [local chart lab](02-labs/README.md) to render defaults and an override, then compare the manifests. A cluster install is optional and requires a disposable namespace.

## Operational boundary

Helm renders templates with values, validates API interactions through the cluster, and records release revisions. A rendered manifest is the key review artifact; chart hooks and CRDs need special attention.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [Helm](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
