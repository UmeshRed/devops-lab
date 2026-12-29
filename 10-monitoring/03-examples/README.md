# Examples: Monitoring

This section teaches examples for Monitoring. Use the [module guide](../README.md) for the larger system model.

## Scenario

A trace connects a slow checkout request to an overloaded database while metrics show impact rate.

## Small inspection example

Run `curl -I http://127.0.0.1:8080/health` to sends a local HTTP HEAD request where a service exposes that health path. This is one piece of evidence, not a complete health check. Review the command's target and permissions before using it in an operational workflow.
