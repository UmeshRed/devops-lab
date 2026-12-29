# Examples: Docker

This section teaches examples for Docker. Use the [module guide](../README.md) for the larger system model.

## Scenario

A CI runner tests one built image and promotes that same artifact between environments.

## Small inspection example

Run `docker ps -a` to lists running and stopped containers. This is one piece of evidence, not a complete health check. Review the command's target and permissions before using it in an operational workflow.
