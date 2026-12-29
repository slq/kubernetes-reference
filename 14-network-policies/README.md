# Network policies

By default every Pod can talk to every other Pod, in all namespaces. A NetworkPolicy limits that. It works in
two steps:

1. As soon as one policy selects a Pod for a direction (incoming or outgoing), everything else in that
   direction is blocked.
2. All policies that select the Pod are added together. Order does not matter, and there is no deny rule.

The book's repository has no examples for this topic. The links go to the Kubernetes documentation instead.

| File | Use it for | Documentation |
|---|---|---|
| [default-deny.yaml](default-deny.yaml) | A closed starting point for a namespace | [Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) |
| [allow-dns.yaml](allow-dns.yaml) | Name lookups; needed with the policy above | same page |
| [allow-between-apps.yaml](allow-between-apps.yaml) | One application calling another | same page |
| [allow-same-namespace.yaml](allow-same-namespace.yaml) | Keeping other namespaces out | same page |
| [allow-from-namespace.yaml](allow-from-namespace.yaml) | Traffic from a Gateway or ingress controller | same page |
| [allow-external-egress.yaml](allow-external-egress.yaml) | Calls to the internet, but not to internal networks | same page |

## A safe order for closing a namespace

1. List who talks to whom.
2. Apply the allow policies. **Careful:** each one already blocks other traffic of the Pods it selects, in its direction.
3. Apply `default-deny.yaml` last, for the Pods that no policy covers yet.
4. Test in a non-production namespace first. Changes also affect Pods that already run.

## Good to know

- **Policies do nothing if the cluster's network plugin does not support them**, and there is no warning. Calico and
  Cilium do; on managed clusters it can be an option you have to turn on. Always test that a blocked connection is really blocked.
- kind supports them since 0.24, but not on every kernel: on Docker Desktop with WSL 2 kernel 5.15 all traffic
  stayed open. A cluster with `networking.disableDefaultCNI: true` and Calico installed did block it.
- Ports are those of the **Pod**, not of the Service.
- Replies to an allowed connection are always allowed.
- Traffic between a Pod and the node it runs on is always allowed, so health probes keep working.
- Pods with `hostNetwork: true` may not be covered. That depends on the network plugin.
- Rules for host names, HTTP paths or explicit denies need extensions of the network plugin.

## Commands

```shell
kubectl get networkpolicy -n demo
kubectl describe networkpolicy orders-from-web -n demo
kubectl run net-test -n demo --labels=app=web --image=busybox:1.37 --rm -it --restart=Never -- wget -qO- -T 3 http://orders
```

A blocked connection usually times out instead of being refused.
