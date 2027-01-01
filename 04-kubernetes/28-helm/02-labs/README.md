# Helm: local chart lab

This lab renders a chart locally and does not install resources into a cluster. Use Helm from a disposable working directory.

## Exercise

1. Create a chart skeleton with `helm create web-lab`.
2. Run `helm lint ./web-lab` and fix reported chart problems.
3. Render the defaults with `helm template web-lab ./web-lab --namespace learning`.
4. Render an override such as `--set replicaCount=2` and compare the resulting Deployment.
5. Inspect image, labels, selectors, ports, probes, and resource settings in the rendered YAML.

## Optional cluster exercise

Only in a disposable namespace, inspect `helm install --dry-run=server --debug web-lab ./web-lab -n learning --create-namespace`. Review output for sensitive values before sharing or logging it. Do not perform a real install unless the cluster and namespace are yours to change.

## Cleanup

The local render creates no Kubernetes resources. If you performed the optional install, remove only that named release and namespace after confirming no other work is present.
