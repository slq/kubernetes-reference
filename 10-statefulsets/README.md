# StatefulSets

For replicas that are not interchangeable, such as database nodes. Each Pod keeps its name, DNS record and
volume, also when it is replaced or moves to another node.

| File | Use it for | Book example |
|---|---|---|
| [statefulset.yaml](statefulset.yaml) | A replicated application with a disk per replica, plus both Services | [sts.quiz.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter16/sts.quiz.yaml), [svc.quiz-pods.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter16/svc.quiz-pods.yaml), [sts.quiz.pvcRetentionPolicy.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter16/sts.quiz.pvcRetentionPolicy.yaml) |
| [statefulset-partitioned-rollout.yaml](statefulset-partitioned-rollout.yaml) | Updating replicas in stages | [sts.quiz.0.2.partition.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter16/sts.quiz.0.2.partition.yaml) |

## StatefulSet or Deployment?

| | Deployment | StatefulSet |
|---|---|---|
| Pod names | Random | Fixed: `store-0`, `store-1` |
| Storage | One PVC shared by all replicas | One PVC per replica |
| Start and stop order | None | One by one, in order, unless `Parallel` |
| Replacing a Pod | New Pod starts at once | Waits until the old Pod is surely gone |

## Good to know

- **Kubernetes does not replicate the data.** The application, or an operator for it, must do that. For
  production databases, look for an operator first.
- PVCs are kept by default when you scale down or delete the StatefulSet. Remove them by hand if you want
  the space back.
- If a node dies, its Pod is not replaced until the node is back or the Pod is force-deleted. Force-delete only when
  you are sure the node is off, or two copies may write to the same data.
- With `OrderedReady`, a Pod that never becomes ready blocks the update. After you fix the template you may also
  have to delete the broken Pod yourself.
- `volumeClaimTemplates` cannot be changed after creation.

## Commands

```shell
kubectl get pods -l app=store -w
kubectl get pvc -l app=store
kubectl rollout status statefulset/store
kubectl patch statefulset staged -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":1}}}}'
kubectl run dns-test --image=busybox:1.37 --rm -it --restart=Never -- nslookup store-pods
```
