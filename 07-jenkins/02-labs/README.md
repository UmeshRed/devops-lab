# Labs: Jenkins

Run one small pipeline stage on an authorized development Jenkins controller.

## Prerequisites

- A reachable Jenkins development instance and permission to create a test job.
- At least one online agent that can run a pipeline.
- No production credentials attached to the test job.

## Steps

1. Create a test Pipeline job and use the short `Jenkinsfile` from the [module guide](../README.md).
2. Run the job once and open its console log.
3. Expected result: the Verify stage completes successfully and prints `This stage runs inside Jenkins`.
4. Note which agent ran it and how long it waited in the queue.

## Cleanup

Delete the disposable test job after recording the result. Do not use a production controller for this exercise.
