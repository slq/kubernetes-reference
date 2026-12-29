# Quotas and limits

Share a cluster fairly between teams. Two objects work together:

- A **ResourceQuota** caps the total of a namespace.
- A **LimitRange** sets defaults and bounds for each container or claim.

The book's repository has no examples for this topic. The links go to the Kubernetes documentation instead.

| File | Use it for | Documentation |
|---|---|---|
| [limit-range.yaml](limit-range.yaml) | Defaults for Pods that set nothing; apply this first | [Limit ranges](https://kubernetes.io/docs/concepts/policy/limit-range/) |
| [resource-quota.yaml](resource-quota.yaml) | Capping CPU, memory and the number of Pods | [Resource quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/) |
| [resource-quota-objects.yaml](resource-quota-objects.yaml) | Capping load balancers, disks and other objects | [Resource quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/) |
| [priority-class-and-quota.yaml](priority-class-and-quota.yaml) | Putting important Pods first, in limited numbers | [Priority and preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/) |

## Requests and limits

| | Request | Limit |
|---|---|---|
| Meaning | What the container is promised | What it may use at most |
| Used by | The scheduler, to pick a node | The node, while the container runs |
| Going over it, CPU | Allowed if the node has CPU to spare | The container is slowed down |
| Going over it, memory | Allowed, but evicted earlier when memory runs short | The container is killed (`OOMKilled`) |

## Good to know

- **A Deployment does not show quota errors directly.** It just has too few Pods. Look at the events of its
  ReplicaSet.
- **Leave room for rolling updates.** With `maxSurge: 1` an update needs one extra Pod within the quota.
- A quota on `requests.cpu` or `limits.memory` makes that value mandatory for every new Pod in the namespace.
- If you set `max` for a resource without a `default`, the maximum becomes the default limit.
- If a container sets a request above the default limit and no limit of its own, it is refused. Set both.
- Quotas reserve nothing. The sum of all quotas can be more than the cluster has.
- A higher priority can push out Pods in **other** namespaces.

## Commands

```shell
kubectl describe quota -n demo
kubectl describe limitrange -n demo
kubectl get events -n demo --field-selector reason=FailedCreate
kubectl get priorityclass
```
