# Secrets: examples

## Example: A Secret manifest in Git is readable by repository users even when its data is base64. Do not print decoded values; restrict mounts and RBAC.

Secret data is base64-encoded by the API representation; encoding is not confidentiality. Access depends on RBAC, etcd encryption configuration, node and process security, and which containers receive the value.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `type; data; stringData; secretKeyRef; volumes.secret`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `type`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
