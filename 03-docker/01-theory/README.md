# Theory: Docker

This section teaches theory for Docker. Use the [module guide](../README.md) for the larger system model.

## Explain it simply

An image is a recipe and packed ingredients; a container is one running serving.

## Technical model

An image is a layered filesystem plus runtime metadata; a container is an isolated process created from it.

## Why it matters

Knowing the model helps predict what a change can affect and which evidence to inspect when the result differs from the request.
