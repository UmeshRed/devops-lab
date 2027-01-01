# CKA Labs: examples

## Example: A correct command sent to the wrong context or namespace can still change the wrong cluster. Verify context and scope before every mutation.

Strong exam practice depends on accurate context selection, efficient kubectl use, manifests, node operations, networking, storage, and evidence-driven troubleshooting. Confirm current exam objectives from the certifying organization.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `contexts; namespaces; nodes; workloads; Services; storage; RBAC; scheduling`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `contexts`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
