# Services

A Service gives a changing set of Pods one stable name and address. It sends traffic to ready Pods whose
labels match its selector.

| File | Use it for | Book example |
|---|---|---|
| [service-clusterip.yaml](service-clusterip.yaml) | Access from inside the cluster; the default | [svc.quote.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter11/svc.quote.yaml) |
| [service-nodeport.yaml](service-nodeport.yaml) | A fixed port on every node | [svc.kiada.nodeport.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter11/svc.kiada.nodeport.yaml) |
| [service-loadbalancer.yaml](service-loadbalancer.yaml) | An external address from the cloud provider | [svc.kiada.loadbalancer.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter11/svc.kiada.loadbalancer.yaml) |
| [service-headless.yaml](service-headless.yaml) | Getting the Pod IPs through DNS | [svc.quote-headless.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter11/svc.quote-headless.yaml) |
| [service-external-name.yaml](service-external-name.yaml) | A DNS alias for an outside host | [svc.time-api.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter11/svc.time-api.yaml) |
| [service-external-endpoints.yaml](service-external-endpoints.yaml) | A Service name for outside IP addresses | [svc.external-service.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter11/svc.external-service.yaml), [ep.external-service.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter11/ep.external-service.yaml) |
| [service-traffic-locality.yaml](service-traffic-locality.yaml) | Staying on the same node or in the same zone | [svc.quote-local.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter11/svc.quote-local.yaml), [svc.quote-topology-aware-hints.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter11/svc.quote-topology-aware-hints.yaml) |
| [pod-dns-config.yaml](pod-dns-config.yaml) | Changing how a Pod resolves names | [pod-with-dns-config.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter11/pod-with-dns-config.yaml) |

For HTTP from outside, one [Gateway](../08-gateway-api/) or [Ingress](../07-ingress/) in front of ClusterIP
Services is usually better than a load balancer per Service.

## When a Service does not answer

1. Does it have endpoints? An empty list means the selector does not match or no Pod is ready.
2. Does `targetPort` match the port the container really listens on?
3. Does the Pod answer directly, through `kubectl port-forward pod/...`?
4. Is the name right? From another namespace, use `web.<namespace>`.

## Good to know

- `externalTrafficPolicy: Local` keeps the client IP. Nodes without a matching Pod get no traffic.
- `internalTrafficPolicy: Local` drops traffic if the client's node has no matching Pod.
- A LoadBalancer stays `<pending>` on clusters without a provider for it, such as plain kind.

## Commands

```shell
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl port-forward service/web 8080:80
kubectl run dns-test --image=busybox:1.37 --rm -it --restart=Never -- nslookup web
```
