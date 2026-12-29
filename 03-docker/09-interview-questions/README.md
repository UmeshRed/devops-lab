# Interview questions: Docker

This section teaches interview questions for Docker. Use the [module guide](../README.md) for the larger system model.

## Question

**Why does container-local data disappear on replacement?**

## Strong answer

Its writable layer belongs to that container instance; use a volume or external service for durable data.

Add the evidence you would gather, the risk of the action, and how you would know recovery worked.
