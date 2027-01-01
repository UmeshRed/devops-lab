# Network Policies: interview questions

## What problem does this resource solve?

Declare allowed Pod ingress and egress when the installed network plugin enforces the API.

## How does Kubernetes implement the desired state?

Policies select Pods and add allowed traffic rules. Once a direction is isolated, traffic is limited to the union of matching allow rules. Enforcement and supported behavior depend on the CNI implementation.

## Which fields and commands would you inspect first?

Start with `podSelector; policyTypes; ingress.from; egress.to; ports` and use: ` kubectl get networkpolicy -A; kubectl describe networkpolicy NAME -n NAMESPACE; kubectl get pods --show-labels -n NAMESPACE `

## What is a common failure mode?

A policy object can be accepted without being enforced by the CNI. Test a permitted and denied flow from real Pods and verify DNS egress if required.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
