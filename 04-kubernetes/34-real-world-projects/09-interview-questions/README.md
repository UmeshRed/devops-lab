# Real-world Projects: interview questions

## What problem does this resource solve?

Combine workload, configuration, networking, storage, security, and operations into a deployable application.

## How does Kubernetes implement the desired state?

A useful project has a clear request path, declarative environment setup, health signals, bounded resource use, and a tested recovery story. A Pod being Running is only one success signal.

## Which fields and commands would you inspect first?

Start with `Deployment; Service; ConfigMap; Secret reference; PVC; probes; policies; telemetry` and use: ` kubectl apply -k ./; kubectl rollout status deployment/NAME -n NAMESPACE; kubectl get pods,svc,pvc -n NAMESPACE `

## What is a common failure mode?

Projects often omit ownership, cleanup, network boundaries, and data recovery. Define those before adding optional tools or production-like complexity.

## Trade-off prompt

When would you choose a different resource or platform component? Explain how the alternative changes identity, lifecycle, security, or operational ownership.
