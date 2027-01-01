# Init containers: examples

## Example: A Pod stuck at Init often has a failing command, image pull error, or volume permission problem. Check init-container events and logs before restarting the Pod.

Init containers run sequentially before application containers. A failed init container is retried according to Pod restart behavior; the application does not start until every init container succeeds.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `spec.initContainers; command; volumeMounts; restartPolicy`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `spec.initContainers`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
