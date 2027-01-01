# Vertical Pod Autoscaler: interview questions

## What problem does this resource solve?

Recommend or adjust container resource requests using observed usage; VPA is an add-on, not a built-in controller.

## How does Kubernetes implement the desired state?

VPA needs its recommender and admission/update components installed. Modes determine whether it only recommends or changes requests, sometimes by recreating Pods. Compatibility with HPA and workload disruption must be evaluated.

## Which fields and commands would you inspect first?

Start with `targetRef; updatePolicy.updateMode; resourcePolicy; status.recommendation` and use: ` kubectl get vpa -A; kubectl describe vpa NAME -n NAMESPACE; kubectl get pods -n NAMESPACE `

## What is a common failure mode?

A missing VPA CRD or controller means no recommendation is produced. Check installation and conditions before changing workload requests.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
