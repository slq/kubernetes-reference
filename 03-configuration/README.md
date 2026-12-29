# Configuration

Keep settings outside the image: ConfigMaps for ordinary values, Secrets for sensitive ones. To mount
them as files, see [04-volumes](../04-volumes/).

| File | Use it for | Book example |
|---|---|---|
| [configmap.yaml](configmap.yaml) | Settings and small configuration files | [cm.kiada-config.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter08/cm.kiada-config.yaml) |
| [secret-opaque.yaml](secret-opaque.yaml) | Passwords, tokens | [secret.kiada-secret-config.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter08/secret.kiada-secret-config.yaml) |
| [secret-tls.yaml](secret-tls.yaml) | A certificate with its key | [secret.kiada-tls.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter08/secret.kiada-tls.yaml) |
| [pod-env-vars.yaml](pod-env-vars.yaml) | Single variables, and variables in arguments | [pod.kiada.env-valueFrom.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter08/pod.kiada.env-valueFrom.yaml), [pod.kiada.env-value-ref-in-args.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter08/pod.kiada.env-value-ref-in-args.yaml) |
| [pod-env-from.yaml](pod-env-from.yaml) | Loading all keys at once | [pod.kiada.envFrom.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter08/pod.kiada.envFrom.yaml) |
| [pod-downward-api-env.yaml](pod-downward-api-env.yaml) | Telling a container its Pod name, IP, node or limits | [pod.kiada.downward-api.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter08/pod.kiada.downward-api.yaml) |
| [pod-image-pull-secret.yaml](pod-image-pull-secret.yaml) | Pulling from a private registry | [pod.private-image.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter08/pod.private-image.yaml) |

## Good to know

- **Secrets are encoded, not encrypted.** Anyone who can read the Secret object, or create Pods in the
  namespace, can get the value. Keep real values out of Git.
- **Environment variables never refresh.** After changing a ConfigMap, restart the Pods. Files mounted
  from a ConfigMap refresh after a short delay, unless they use `subPath`.
- A Pod does not start if a referenced ConfigMap, Secret or key is missing, unless it is marked `optional`.
- A ConfigMap or Secret can hold about 1 MiB.
- `$(NAME)` in `args` is filled in by Kubernetes. `$NAME` works only inside a shell.

| Dockerfile | Pod | Meaning |
|---|---|---|
| `ENTRYPOINT` | `command` | The program |
| `CMD` | `args` | Its arguments |

## Commands

```shell
kubectl create configmap web-config --from-file=app.properties --from-literal=LOG_LEVEL=info --dry-run=client -o yaml
kubectl create secret tls web-tls --cert=tls.crt --key=tls.key
kubectl get secret web-secret -o go-template='{{.data.DB_USER | base64decode}}'
kubectl rollout restart deployment/web
```
