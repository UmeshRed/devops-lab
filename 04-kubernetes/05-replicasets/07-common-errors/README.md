# ReplicaSets: common errors

## The requested behavior does not appear

**Likely cause:** the resource is not reconciled, a referenced object is missing, or the selected Pods do not match.

**Check:** run `kubectl describe` on the resource, inspect its events and status, and compare `spec.replicas; spec.selector; spec.template; status.readyReplicas` with the live related objects.

**Correct:** fix one reference or field, apply the corrected manifest, and wait for the controller to report the expected state.

## Resource remains pending or unavailable

Manually changing a Deployment-owned ReplicaSet is temporary because the Deployment may reconcile from its Pod template. Change the Deployment instead.

Use the command sequence in the [commands section](../05-commands/README.md); do not delete the object until its owner and data impact are understood.

## Schema or version mismatch

Check the API version served by the cluster and use `kubectl explain` against its schema. Custom resource definitions must be installed before their resources can be accepted.
