# Theory: Ansible

This section teaches theory for Ansible. Use the [module guide](../README.md) for the larger system model.

## Explain it simply

A checklist is applied to selected rooms, skipping steps already complete.

## Technical model

Inventory selects hosts; plays target groups; tasks call modules to move hosts toward requested state.

## Why it matters

Knowing the model helps predict what a change can affect and which evidence to inspect when the result differs from the request.
