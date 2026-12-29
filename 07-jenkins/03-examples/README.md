# Examples: Jenkins

This section teaches examples for Jenkins. Use the [module guide](../README.md) for the larger system model.

## Scenario

Linux test jobs and Windows packaging jobs run on separate agent pools.

## Small inspection example

Run `java -version` to checks Java availability; Jenkins also needs its configured controller and agents. This is one piece of evidence, not a complete health check. Review the command's target and permissions before using it in an operational workflow.
