# Deployments

The standard way to run a stateless application. A Deployment creates a ReplicaSet for each version, and the
ReplicaSet keeps the wanted number of Pods running. You should not need to create ReplicaSets yourself.

| File | Use it for | Book example |
|---|---|---|
| [deployment.yaml](deployment.yaml) | Most applications; start here | [deploy.kiada.0.7.rollingUpdate.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter15/deploy.kiada.0.7.rollingUpdate.yaml), [deploy.kiada.0.7.minReadySeconds.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter15/deploy.kiada.0.7.minReadySeconds.yaml) |
| [deployment-recreate.yaml](deployment-recreate.yaml) | Versions that must not run side by side | [deploy.kiada.recreate.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter15/deploy.kiada.recreate.yaml) |
| [deployment-canary.yaml](deployment-canary.yaml) | Trying a new version on a few Pods | [chapter 15](https://github.com/luksa/kubernetes-in-action-2nd-edition/tree/master/Chapter15) |

The resource and security settings in `deployment.yaml` are additions; the book's example does not have them.

## Which update strategy?

| Strategy | Downtime | How |
|---|---|---|
| Rolling update | No | `type: RollingUpdate`, the default |
| Recreate | Yes | `type: Recreate` |
| Canary | No | Two Deployments and a [weighted route](../08-gateway-api/httproute-canary.yaml) |
| Blue/green | No | Two full Deployments; switch by changing the `rel` label in the Service selector |

## Good to know

- **A rolling update is only as safe as the readiness probe.** Without one, a broken version replaces the
  working one.
- A failed rollout stops, but does **not** roll back by itself. Run `kubectl rollout undo`.
- The selector cannot be changed after creation.
- Leave `replicas` out of the file if an [autoscaler](../15-autoscaling/) manages it. Otherwise every apply resets the number.
- Use a fixed image tag, not `latest`. Without a change in the Pod template there is no rollout.

## Commands

```shell
kubectl set image deployment/web web=nginxinc/nginx-unprivileged:1.29-alpine
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
kubectl rollout pause deployment/web
kubectl rollout restart deployment/web
kubectl scale deployment/web --replicas=5
```
