# Cheat sheets: AWS

This section teaches cheat sheets for AWS. Use the [module guide](../README.md) for the larger system model.

## Safe operating loop

1. Confirm context and identity.
2. Inspect with `aws sts get-caller-identity`.
3. Compare observed state with the intended result.
4. Make one scoped, reviewable change.
5. Verify behavior and record follow-up.

Do not use a short command list as a substitute for understanding flags or impact.
