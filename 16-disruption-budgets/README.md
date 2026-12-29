# Disruption budgets

A PodDisruptionBudget (PDB) limits how many Pods of an application may be down at once **because of planned
work**, such as draining a node for an upgrade. How it works:

1. Someone, or a node autoscaler, drains a node.
2. For each Pod, Kubernetes checks whether removing it would break the budget.
3. If so, the request is refused, and the drain tries again until a replacement is ready elsewhere.

The book's repository has no examples for this topic. The links go to the Kubernetes documentation instead.

| File | Use it for | Documentation |
|---|---|---|
| [pdb-max-unavailable.yaml](pdb-max-unavailable.yaml) | Stateless applications; start here | [Configure a PDB](https://kubernetes.io/docs/tasks/run-application/configure-pdb/) |
| [pdb-min-available.yaml](pdb-min-available.yaml) | Systems that need a majority, such as databases | [Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) |

## What a budget covers

| Event | Covered? |
|---|---|
| `kubectl drain`, node upgrades, scaling nodes down | Yes |
| Node crash, out of memory | No |
| `kubectl delete pod` | No |
| Rolling update of the Deployment | No; use `maxUnavailable` in the Deployment |

## Good to know

- **A budget that allows zero disruptions blocks node drains and cluster upgrades.** This happens with
  `maxUnavailable: 0`, or with `minAvailable` equal to the number of replicas.
- An application with one replica cannot have both a strict budget and smooth upgrades. Run two or more.
- Do not let two budgets select the same Pod. Evicting it then fails.
- Without `unhealthyPodEvictionPolicy: AlwaysAllow`, Pods that never become ready can block a drain. The field is
  left out for `store`, because a database replica that is not ready may still hold data that others need.

## Commands

```shell
kubectl get pdb -A
kubectl describe pdb web
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --dry-run=server
```

In the output of `kubectl get pdb`, `ALLOWED DISRUPTIONS` of 0 means a drain would wait right now.
