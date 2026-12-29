# Troubleshooting: Docker

This section teaches troubleshooting for Docker. Use the [module guide](../README.md) for the larger system model.

## Investigation sequence

1. Confirm target and scope.
2. Record the symptom and recent change.
3. Run `docker ps -a`; expected: lists running and stopped containers.
4. Check likely causes: Check engine state, socket path, user permissions, and daemon logs.
5. Choose a reversible mitigation and verify user-visible behavior.

Separate observations from hypotheses in the incident record.
