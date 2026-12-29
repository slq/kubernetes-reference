# Volumes

Volumes that live and die with the Pod, or that bring in files from elsewhere. For data that must outlive
the Pod, see [05-persistent-storage](../05-persistent-storage/).

| File | Use it for | Book example |
|---|---|---|
| [pod-emptydir.yaml](pod-emptydir.yaml) | Scratch space, sharing files between containers | [pod.quiz.emptydir.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter09/pod.quiz.emptydir.yaml) |
| [pod-configmap-volume.yaml](pod-configmap-volume.yaml) | Configuration files | [pod.kiada-ssl.configmap-volume.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter09/pod.kiada-ssl.configmap-volume.yaml) |
| [pod-secret-volume.yaml](pod-secret-volume.yaml) | Certificates and keys with the right permissions | [pod.kiada-ssl.secret-volume-permissions.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter09/pod.kiada-ssl.secret-volume-permissions.yaml) |
| [pod-projected-volume.yaml](pod-projected-volume.yaml) | Several sources in one directory | [pod.kiada-ssl.projected-volume.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter09/pod.kiada-ssl.projected-volume.yaml) |
| [pod-hostpath.yaml](pod-hostpath.yaml) | Reading files of the node | [pod.node-explorer.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter09/pod.node-explorer.yaml) |
| [pod-image-volume.yaml](pod-image-volume.yaml) | Shipping data files as a container image | [pod.quiz.imagevolume.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter09/pod.quiz.imagevolume.yaml) |

## Good to know

- A volume is declared once under `spec.volumes`, then mounted by name in each container that needs it.
- Mounting a volume **hides** whatever the image had in that directory. Use `subPath` to add one file only.
- **Files mounted with `subPath` do not refresh** when the ConfigMap or Secret changes.
- `emptyDir` survives a container crash, but not the deletion or eviction of the Pod.
- `hostPath` is a security risk and ties the Pod to the data of one node. Do not use it as application storage.
- A Pod stuck in `ContainerCreating` often waits for a missing ConfigMap or Secret. `kubectl describe pod`
  shows which one.
