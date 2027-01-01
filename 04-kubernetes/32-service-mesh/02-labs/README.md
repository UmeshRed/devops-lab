# Service Mesh: lab

There is no portable mesh manifest. This exercise requires a disposable cluster with a mesh already installed and a version-specific lab guide from that implementation. Do not install or inject a mesh into a shared namespace as an experiment.

## Trace a request path

1. Verify the current context and identify the mesh control-plane version and mode.
2. Pick an existing sample service with a client and server workload.
3. Draw the request path, including proxies or node-level data-plane components.
4. Inspect identity and traffic policy for both workloads.
5. Compare one baseline request with the mesh-enabled request using the platform’s telemetry.
6. Review how retries, timeouts, and proxy failure affect the request.

Use the implementation’s supported commands and APIs. For Istio, begin with `istioctl version`, `istioctl analyze -A`, and `istioctl proxy-status`.

## Cleanup

Remove only resources created by the lab guide. Confirm that workload enrollment and traffic policy returned to the original state.
