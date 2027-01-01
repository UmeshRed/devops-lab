# Security Context: examples

## Example: A Pod can fail to start when an image requires root or a mounted directory is not writable by its configured UID. Inspect events and correct image or volume ownership.

Pod-level settings can establish user, group, and filesystem behavior; container-level settings can set capabilities and privilege escalation. Admission policy, runtime, kernel, and volume driver behavior affect enforcement.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `runAsNonRoot; runAsUser; runAsGroup; fsGroup; allowPrivilegeEscalation; capabilities; seccompProfile`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `runAsNonRoot`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
