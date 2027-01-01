# cert-manager: interview questions

## What problem does this resource solve?

Automate certificate issuance and renewal through issuer and certificate resources.

## How does Kubernetes implement the desired state?

cert-manager is an add-on controller. A Certificate references an Issuer or ClusterIssuer; ACME flows can create Orders and Challenges that depend on DNS or HTTP reachability.

## Which fields and commands would you inspect first?

Start with `Issuer; ClusterIssuer; Certificate; CertificateRequest; Order; Challenge` and use: ` kubectl get issuer,clusterissuer,certificate -A; kubectl describe certificate NAME -n NAMESPACE; kubectl get challenges,orders -A `

## What is a common failure mode?

A certificate can remain not Ready because issuer credentials, DNS propagation, HTTP routing, or challenge permissions are wrong. Follow status and events down the resource chain.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
