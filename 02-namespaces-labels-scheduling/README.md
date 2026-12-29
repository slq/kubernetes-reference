# Namespaces, labels and scheduling

Ways to organise objects and to control which node a Pod runs on.

| File | Use it for | Book example |
|---|---|---|
| [namespace.yaml](namespace.yaml) | Separating teams, applications or environments | [ns.kiada-test2.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter07/ns.kiada-test2.yaml) |
| [pod-labels-annotations.yaml](pod-labels-annotations.yaml) | Labelling objects in a consistent way | [pod.pod-with-annotations.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter07/pod.pod-with-annotations.yaml) |
| [pod-node-selector.yaml](pod-node-selector.yaml) | A simple "only on nodes with this label" rule | [pod.kiada-front-end.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter07/pod.kiada-front-end.yaml) |
| [pod-node-affinity.yaml](pod-node-affinity.yaml) | Hard and soft rules, or excluding nodes | [pod.kiada-front-end-affinity.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter07/pod.kiada-front-end-affinity.yaml) |

## Good to know

- **Deleting a namespace deletes everything in it.**
- Namespaces do not block network traffic. That takes a [NetworkPolicy](../14-network-policies/).
- Nodes, PersistentVolumes, StorageClasses and namespaces do not belong to any namespace.
- Node rules are checked when the Pod is scheduled. Changing a node label later does not move Pods that
  already run, except for DaemonSets.
- Selectors choose nodes *for* a Pod. To keep Pods *away* from a node, use a taint; see
  [11-daemonsets](../11-daemonsets/) for tolerations.

## Commands

```shell
kubectl config set-context --current --namespace=demo
kubectl get pods -A
kubectl get pods -l 'app=web,rel in (stable,canary)'
kubectl get pods -L app,rel --show-labels
kubectl label pod web rel=canary --overwrite
kubectl label node <node> disktype=ssd
kubectl label node <node> disktype-
```
