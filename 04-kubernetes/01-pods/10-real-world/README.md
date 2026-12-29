# Pods in real systems

Pods provide a shared execution boundary for containers that need to live together. Common examples include an application with a local proxy, a process with a helper that refreshes a shared file, or a short-lived debugging container in an isolated namespace.

In a web platform, a Deployment may create many API Pods and a Service routes requests to ready ones. Each Pod has its own IP; clients use the Service's stable address rather than pinning to one Pod. The Pod's ephemeral identity lets the controller replace a failed copy.

An observability agent that must run once on every eligible node is often a DaemonSet, rather than one manually managed Pod per node. A batch export that exits when finished is often a Job. Selecting the controller to match the lifecycle prevents an operator from having to recreate Pods by hand.

Named companies often use container orchestration, but their internal Pod designs vary. These examples describe common patterns rather than asserting private architecture details about a specific company.
