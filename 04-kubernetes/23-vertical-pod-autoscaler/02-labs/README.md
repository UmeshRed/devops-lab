# Vertical Pod Autoscaler: lab

This lab requires the VPA CRDs and controllers to be installed in a disposable cluster. VPA is an add-on; do not apply the example if `kubectl api-resources` does not list `verticalpodautoscalers`.

## Recommendation-only exercise

1. Confirm context and inspect a test Deployment with resource requests.
2. Create a VPA targeting that Deployment with `updateMode: Off`.
3. Wait for VPA status to contain a recommendation and inspect lower, target, and upper values.
4. Compare those values with observed usage and current requests.
5. Delete the VPA object and confirm the Deployment was not changed.

Use the installed VPA version’s API documentation. Recommendation timing depends on the metrics history available to the recommender.
