# cert-manager: examples

## Example: A certificate can remain not Ready because issuer credentials, DNS propagation, HTTP routing, or challenge permissions are wrong. Follow status and events down the resource chain.

cert-manager is an add-on controller. A Certificate references an Issuer or ClusterIssuer; ACME flows can create Orders and Challenges that depend on DNS or HTTP reachability.

A useful example must make the relationship between configuration and observable behavior explicit. Inspect these fields first: `Issuer; ClusterIssuer; Certificate; CertificateRequest; Order; Challenge`. The example should make one change at a time so the effect is attributable.

## Change one input

Start with the chapter’s baseline manifest. Change one field related to `Issuer`, predict the result, apply in a disposable namespace, and verify the status and dependent resources.

## What this example does not prove

A successful local exercise does not establish production availability, security, or backup behavior. Those depend on cluster add-ons and workload design.
