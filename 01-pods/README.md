# Pods

A Pod is one or more containers that run together on one node and share a network address. You
rarely create Pods directly in production; everything here also goes under `spec.template` of a
Deployment, StatefulSet, DaemonSet or Job.

| File | Use it for | Book example |
|---|---|---|
| [pod-basic.yaml](pod-basic.yaml) | The smallest useful Pod | [pod.kiada.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter05/pod.kiada.yaml) |
| [pod-init-and-sidecar.yaml](pod-init-and-sidecar.yaml) | Preparing something first, or running a helper next to the application | [pod.kiada-native-sidecar.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter05/pod.kiada-native-sidecar.yaml) |
| [pod-health-probes.yaml](pod-health-probes.yaml) | Restarting stuck containers and holding back traffic | [pod.kiada-startup-probe.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter06/pod.kiada-startup-probe.yaml), [pod.kiada-readiness.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter11/pod.kiada-readiness.yaml) |
| [pod-lifecycle-hooks.yaml](pod-lifecycle-hooks.yaml) | Running something after start, shutting down cleanly | [pod.quote-prestop.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter06/pod.quote-prestop.yaml) |

## Which probe?

| Probe | Question | When it fails |
|---|---|---|
| startup | Has it started yet? | The container is restarted |
| liveness | Is it stuck? | The container is restarted |
| readiness | Can it take requests now? | The Pod gets no Service traffic, but keeps running |

## Good to know

- **Do not check other systems in a liveness probe.** If the database goes down, every Pod that checks
  it restarts, which makes things worse.
- Init containers run one at a time. The next one starts when the previous one has finished, or, for a
  sidecar, when it has started.
- `postStart` runs at the same time as the main process. The container is not marked running until the
  hook ends, and a failing hook gets the container killed.
- A process that runs through `sh -c` may never see the stop signal. Start it with `exec`, or directly.
  Most `busybox` examples here ignore the signal too, so deleting them takes the full 30 seconds.

## Commands

```shell
kubectl run test --image=busybox:1.37 --rm -it --restart=Never -- sh
kubectl port-forward pod/web 8080:8080
kubectl logs web-init-sidecar -c log-tailer -f
kubectl logs <pod> --previous
kubectl exec -it web -- sh
kubectl debug -it web --image=busybox:1.37 --target=web
kubectl describe pod web
```
