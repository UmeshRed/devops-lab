# cert-manager

Automate certificate issuance and renewal through issuer and certificate resources.

## Mental model

cert-manager is an add-on controller. A Certificate references an Issuer or ClusterIssuer; ACME flows can create Orders and Challenges that depend on DNS or HTTP reachability.

cert-manager adds CRDs and controllers. Certificate resources express desired certificate state; cert-manager coordinates issuer-specific requests and challenges, then writes the resulting key pair to a Secret.

## First checks

```sh
kubectl get issuer,clusterissuer,certificate -A; kubectl describe certificate NAME -n NAMESPACE; kubectl get challenges,orders -A
```

Start with the object, its status, recent events, and its dependencies. Do not infer success from object creation alone.

## Failure to understand

A certificate can remain not Ready because issuer credentials, DNS propagation, HTTP routing, or challenge permissions are wrong. Follow status and events down the resource chain.

## Practice exercise

In a disposable namespace or cluster, apply the smallest example from the [YAML section](04-yaml/README.md), observe the result, change one relevant field, and verify the new status. Check the [lab guide](02-labs/README.md) for the safe scope and cleanup boundary.

## Operational boundary

cert-manager is an add-on controller. A Certificate references an Issuer or ClusterIssuer; ACME flows can create Orders and Challenges that depend on DNS or HTTP reachability.

For core APIs, confirm the fields served by the target cluster. For add-ons, storage drivers, CNIs, and cloud integrations, verify behavior against the implementation and version actually installed.

## References

- [cert-manager](14-references/README.md)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)
