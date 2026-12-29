# Local cluster

A three-node cluster in Docker, made with [kind](https://kind.sigs.k8s.io/). Use it to try the other
manifests without touching a shared cluster.

| File | Use it for | Book example |
|---|---|---|
| [kind-multi-node.yaml](kind-multi-node.yaml) | One control plane and two workers, with ports 80, 443 and 30080 open on your machine | [ch. 3](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter03/kind-multi-node.yaml), [ch. 16](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter16/kind-multi-node.yaml) |

## Commands

```shell
kind create cluster --name k8s-ref --config kind-multi-node.yaml
kubectl config use-context kind-k8s-ref
kind delete cluster --name k8s-ref
```

If the control plane does not start, your Docker may still use cgroup v1, an old Linux way of limiting
resources that recent Kubernetes versions refuse. Check it, and pick an older version if the answer is 1:

```shell
docker info --format '{{.CgroupVersion}}'
kind create cluster --name k8s-ref --config kind-multi-node.yaml --image kindest/node:v1.34.11
```

## Good to know

- `kind create cluster` **switches your current kubectl context** to the new cluster.
- Creation fails if ports 80, 443 or 30080 are taken. Change `hostPort` in that case.
- Port mappings and node counts cannot be changed later. Delete the cluster and create it again.
- The ports are open on your own machine only (`listenAddress`). An ingress controller must run on the control
  plane node to receive that traffic: give it `nodeSelector: {ingress-ready: "true"}`.
- **Network policies may silently do nothing.** kind's network plugin needs a kernel feature (NFQUEUE) that
  some WSL 2 kernels lack. See [14-network-policies](../14-network-policies/) for a way around it.
- Load an image you built locally with `kind load docker-image <image> --name k8s-ref`.
- kind has a default StorageClass, but no ingress controller, Gateway API or volume snapshots.
