# Jobs and CronJobs

A Job runs Pods until the work is done. A CronJob creates a Job on a schedule.

| File | Use it for | Book example |
|---|---|---|
| [job.yaml](job.yaml) | A one-off task, such as a database migration | [job.quiz-init.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter18/job.quiz-init.yaml), [job.demo-deadline.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter18/job.demo-deadline.yaml), [job.demo-ttl.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter18/job.demo-ttl.yaml) |
| [job-parallel-indexed.yaml](job-parallel-indexed.yaml) | A fixed number of numbered parts | [job.aggregate-responses-2021-indexed.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter18/job.aggregate-responses-2021-indexed.yaml) |
| [job-work-queue.yaml](job-work-queue.yaml) | Workers that empty a queue | [job.aggregate-responses-queue-coarse.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter18/job.aggregate-responses-queue-coarse.yaml), [job.aggregate-responses-queue-fine.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter18/job.aggregate-responses-queue-fine.yaml) |
| [job-with-sidecar.yaml](job-with-sidecar.yaml) | A task that needs a helper container | [job.demo-good-sidecar.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter18/job.demo-good-sidecar.yaml) |
| [cronjob.yaml](cronjob.yaml) | Anything on a schedule | [cj.aggregate-responses-daily.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter18/cj.aggregate-responses-daily.yaml), [cj.concurrency-forbid.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter18/cj.concurrency-forbid.yaml), [cj.startingDeadlineSeconds.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter18/cj.startingDeadlineSeconds.yaml) |

## What happens when a container fails?

| `restartPolicy` | Effect | Choose it when |
|---|---|---|
| `Never` | A new Pod is created; the failed one stays | You want to read the logs of failed attempts |
| `OnFailure` | The container restarts in the same Pod | You want fewer leftover Pods |

`Always` is not allowed for the main containers of a Job.

## Good to know

- **Make tasks safe to run twice.** Kubernetes can start the same work more than once.
- A sidecar that ignores the stop signal delays the end of the Job by the grace period, 30 seconds by default.
- Set `activeDeadlineSeconds`. Without it, a task that hangs runs forever.
- With `ttlSecondsAfterFinished` the logs disappear along with the Pods. Send them elsewhere if you need them.
- A Job's Pod template cannot be changed. Delete the Job and create it again.
- The default `concurrencyPolicy` is `Allow`, so slow runs pile up.

## Commands

```shell
kubectl create job manual-run --from=cronjob/nightly-cleanup
kubectl wait --for=condition=complete job/one-off-task --timeout=120s
kubectl logs job/one-off-task
kubectl get pods -l batch.kubernetes.io/job-name=monthly-report
kubectl patch cronjob nightly-cleanup -p '{"spec":{"suspend":true}}'
```
