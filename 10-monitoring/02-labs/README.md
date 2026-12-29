# Labs: Monitoring

This section teaches labs for Monitoring. Use the [module guide](../README.md) for the larger system model.

## Goal

Perform a bounded, read-only check. Confirm the target context first.

Prerequisite: a local service is already listening on port 8080 and exposes `/health`. If not, use an endpoint documented by your own service; this exercise does not start a server.

## Steps

1. Run `curl -I http://127.0.0.1:8080/health`.
2. Expected result: sends a local HTTP HEAD request where a service exposes that health path.
3. Record what it tells you and one thing it does not prove.

## Cleanup

This check creates no resources, so there is nothing to clean up. Use a disposable environment for any state-changing exercise.
