# CronJobs: cheat sheet

| Question | Inspect |
| --- | --- |
| What object is declared? | `schedule` |
| What drives or selects it? | ` timeZone` |
| What reports progress? | `status`, conditions, and events |
| What is the first failure clue? | A schedule is not an exactly-once guarantee. Long jobs with Allow can overlap; Forbid skips a run while the previous one is active. Make the job idempotent. |

## Commands

```sh
kubectl get cronjobs,jobs -n NAMESPACE; kubectl describe cronjob NAME -n NAMESPACE; kubectl create job manual-run --from=cronjob/NAME -n NAMESPACE
```

## Safe reminders

- Confirm context and namespace before a mutation.
- Compare selectors and references exactly, including namespace.
- Read events before changing the workload.
- Know whether cleanup removes data or affects other workloads.
