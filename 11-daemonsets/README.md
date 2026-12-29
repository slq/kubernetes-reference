# DaemonSets

Runs one Pod on every node, or on every node that matches. Typical uses are log collection, monitoring,
networking and storage drivers. New nodes get a Pod automatically.

| File | Use it for | Book example |
|---|---|---|
| [daemonset.yaml](daemonset.yaml) | An agent on every node, including tainted ones | [ds.node-agent.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter17/ds.node-agent.yaml), [ds.demo.tolerateAllTaints.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter17/ds.demo.tolerateAllTaints.yaml), [ds.demo.v2.rollingUpdate.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter17/ds.demo.v2.rollingUpdate.yaml) |
| [daemonset-node-subset.yaml](daemonset-node-subset.yaml) | Only some nodes, such as those with a GPU | [ds.demo.nodeSelector.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter17/ds.demo.nodeSelector.yaml) |
| [daemonset-local-access.yaml](daemonset-local-access.yaml) | Letting Pods reach the agent on their own node | [ds.node-agent.hostPort.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter17/ds.node-agent.hostPort.yaml), [ds.node-agent.hostNetwork.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter17/ds.node-agent.hostNetwork.yaml), [svc.node-agent.local.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter17/svc.node-agent.local.yaml) |

## How Pods reach the agent on their node

| Option | Upside | Downside |
|---|---|---|
| Service with `internalTrafficPolicy: Local` | Plain DNS name, nothing opened on the node | No answer while the local agent is down |
| `hostPort` | Works from outside the cluster too | The port must be free on every node |
| `hostNetwork: true` | The agent sees the node's real network | Weakest isolation |

For the last two, the client needs the node IP; see
[pod-downward-api-env.yaml](../03-configuration/pod-downward-api-env.yaml).

## Good to know

- There is no `replicas` field. The number of Pods follows the number of matching nodes.
- `tolerations` with only `operator: Exists` accepts **every** taint, including those on control plane nodes.
- `kubectl drain` needs `--ignore-daemonsets`.
- Requests are reserved on every node, so small numbers add up.

## Commands

```shell
kubectl get daemonset node-agent
kubectl get pods -l app=node-agent -o wide
kubectl rollout status daemonset/node-agent
```
