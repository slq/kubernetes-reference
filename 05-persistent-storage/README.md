# Persistent storage

Storage that outlives Pods. The parts work together like this:

1. A **StorageClass** says which kind of disk can be created and by which driver.
2. A **PersistentVolumeClaim** (PVC) asks for an amount of storage from a class.
3. The driver creates a **PersistentVolume** (PV), the actual disk, and ties it to the PVC.
4. A **Pod** mounts the PVC by name.

| File | Use it for | Book example |
|---|---|---|
| [pvc-and-pod.yaml](pvc-and-pod.yaml) | The everyday case; start here | [pvc.quiz-data.default.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter10/pvc.quiz-data.default.yaml), [pod.quiz.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter10/pod.quiz.yaml) |
| [storageclass.yaml](storageclass.yaml) | Defining your own disk type | [sc.filestore.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter10/sc.filestore.yaml) |
| [pvc-shared-rwx.yaml](pvc-shared-rwx.yaml) | Files shared by Pods on several nodes | [pvc.demo-read-write-many.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter10/pvc.demo-read-write-many.yaml) |
| [pv-local-static.yaml](pv-local-static.yaml) | Using an existing disk on one node | [sc.local.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter10/sc.local.yaml), [pv.local-disk-on-my-node.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter10/pv.local-disk-on-my-node.yaml) |
| [volume-snapshot.yaml](volume-snapshot.yaml) | Taking a point-in-time copy | [vs.quiz-data-1.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter10/vs.quiz-data-1.yaml), [vsclass.pd-csi.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter10/vsclass.pd-csi.yaml) |
| [pvc-from-snapshot.yaml](pvc-from-snapshot.yaml) | Restoring that copy | [pvc.quiz-data-from-snapshot.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter10/pvc.quiz-data-from-snapshot.yaml) |
| [pod-generic-ephemeral-volume.yaml](pod-generic-ephemeral-volume.yaml) | A large scratch disk, removed with the Pod | [pod.demo-ephemeral.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter10/pod.demo-ephemeral.yaml) |

## Access modes

| Mode | Short | Who can mount it |
|---|---|---|
| ReadWriteOnce | RWO | Any number of Pods, but all on **one node** |
| ReadWriteOncePod | RWOP | A single Pod in the whole cluster; needs a CSI driver |
| ReadOnlyMany | ROX | Many nodes, read-only |
| ReadWriteMany | RWX | Many nodes, read and write; needs file storage |

## Common drivers

| Platform | Block disks | Shared files |
|---|---|---|
| AWS | `ebs.csi.aws.com` | `efs.csi.aws.com` |
| Azure | `disk.csi.azure.com` | `file.csi.azure.com` |
| Google Cloud | `pd.csi.storage.gke.io` | `filestore.csi.storage.gke.io` |
| kind | `rancher.io/local-path` | not available |

## Good to know

- **With `reclaimPolicy: Delete`, deleting the PVC deletes the data.** Use `Retain` for data that matters.
- With `WaitForFirstConsumer`, a PVC stays `Pending` until a Pod uses it. That is normal.
- A PVC can grow, if the class allows it, but never shrink.
- A snapshot is not a full backup. It normally lives in the same cloud account as the disk.

## Commands

```shell
kubectl get storageclass
kubectl get pvc,pv
kubectl describe pvc app-data
kubectl patch pvc app-data -p '{"spec":{"resources":{"requests":{"storage":"5Gi"}}}}'
kubectl get volumesnapshot
```
