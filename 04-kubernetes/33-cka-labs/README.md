# CKA Labs

Practice Kubernetes cluster administration tasks under time pressure in a disposable cluster.

## Mental model

Strong exam practice depends on accurate context selection, efficient kubectl use, manifests, node operations, networking, storage, and evidence-driven troubleshooting. Confirm current exam objectives from the certifying organization.

This chapter is a practice curriculum, not one Kubernetes resource. Exam objectives and allowed tools can change, so confirm the current objectives with the certifying organization and practice against a disposable cluster.

## First checks

```sh
kubectl config current-context; kubectl get nodes; kubectl explain RESOURCE.spec; kubectl get events -A
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A correct command sent to the wrong context or namespace can still change the wrong cluster. Verify context and scope before every mutation.

## Practice exercise

Use the [time-boxed administration exercise](02-labs/README.md) in a disposable cluster. Verify the current exam objectives with the certifying organization before structuring a study plan.

## Operational boundary

Strong exam practice depends on accurate context selection, efficient kubectl use, manifests, node operations, networking, storage, and evidence-driven troubleshooting. Confirm current exam objectives from the certifying organization.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [CKA Labs](14-references/README.md)
