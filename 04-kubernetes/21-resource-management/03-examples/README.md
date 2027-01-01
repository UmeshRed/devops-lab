# Resource Management: examples

## Example: A Pod can be Pending when requests do not fit; a container can restart after OOM; CPU throttling may increase latency. Use events and metrics to distinguish them.

The scheduler places Pods using requests. CPU limits can throttle; memory above a limit can lead to an OOM kill. Namespace quotas and limit ranges constrain aggregate or per-object declarations.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `resources.requests; resources.limits; ResourceQuota; LimitRange; QoS class`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `resources.requests`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
