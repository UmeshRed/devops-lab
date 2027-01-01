# CKA labs: task loop

```mermaid
flowchart TD
  Task[Read task and constraints] --> Context[Confirm context and namespace]
  Context --> Inspect[Inspect current objects]
  Inspect --> Change[Make the smallest requested change]
  Change --> Verify[Verify desired state and dependencies]
  Verify --> Cleanup[Clean up only practice resources]
```

Time pressure does not change the safety order: verify the target, act narrowly, then check the result. Confirm current exam objectives from the Linux Foundation before scheduling or preparing for the exam.
