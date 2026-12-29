# Gateway API

The successor to Ingress. The work is split over three kinds of objects:

1. A **GatewayClass** names the controller. It usually comes with the controller you install.
2. A **Gateway** opens ports and holds certificates. Usually owned by a platform team.
3. A **route** (HTTPRoute, GRPCRoute, TLSRoute) sends matching traffic to Services. Usually owned by the
   application team.

| File | Use it for | Book example |
|---|---|---|
| [gateway.yaml](gateway.yaml) | HTTP and HTTPS listeners; the routes below attach to it | [gtw.kiada.tls-terminate.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/gtw.kiada.tls-terminate.yaml) |
| [gateway-shared.yaml](gateway-shared.yaml) | One Gateway for several namespaces | [gtw.shared.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/gtw.shared.yaml), [httproute.cross-namespace-gateway.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/httproute.cross-namespace-gateway.yaml) |
| [httproute-basic.yaml](httproute-basic.yaml) | Routing by host and path | [httproute.kiada.full.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/httproute.kiada.full.yaml) |
| [httproute-matching.yaml](httproute-matching.yaml) | Routing by method, header or query parameter | [httproute.kiada.header-exact.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/httproute.kiada.header-exact.yaml), [httproute.kiada.queryparams-exact.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/httproute.kiada.queryparams-exact.yaml) |
| [httproute-canary.yaml](httproute-canary.yaml) | Sending a share of traffic to a new version | [httproute.kiada.splitting.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/httproute.kiada.splitting.yaml) |
| [httproute-redirect-and-rewrite.yaml](httproute-redirect-and-rewrite.yaml) | HTTP to HTTPS, removing a path prefix | [httproute.kiada.requestRedirect.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/httproute.kiada.requestRedirect.yaml), [httproute.kiada.urlRewrite.replacePrefixMatch.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/httproute.kiada.urlRewrite.replacePrefixMatch.yaml) |
| [httproute-headers-and-mirror.yaml](httproute-headers-and-mirror.yaml) | Changing headers, copying traffic for testing | [httproute.kiada.requestHeaderModifier.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/httproute.kiada.requestHeaderModifier.yaml), [httproute.kiada.mirroring.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/httproute.kiada.mirroring.yaml) |
| [httproute-cross-namespace-backend.yaml](httproute-cross-namespace-backend.yaml) | Reaching a Service in another namespace | [httproute.cross-namespace-backend.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/httproute.cross-namespace-backend.yaml), [referencegrant…yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/referencegrant.from-httproutes-in-kiada-to-some-service.yaml) |
| [grpcroute.yaml](grpcroute.yaml) | Routing gRPC calls | [grpcroute.test.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/grpcroute.test.yaml) |
| [tlsroute-passthrough.yaml](tlsroute-passthrough.yaml) | Ending TLS in the Pod | [gtw.kiada.tls-passthrough.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/gtw.kiada.tls-passthrough.yaml), [tlsroute.kiada.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter13/tlsroute.kiada.yaml) |

The HTTPRoute files are alternatives for the same host, so apply one at a time. Services such as `orders`,
`billing` and `secure-app` are placeholders.

## API versions

| Kind | Version used here | Available since Gateway API |
|---|---|---|
| Gateway, HTTPRoute, GRPCRoute | `v1` | before 1.3 |
| TLSRoute | `v1` | 1.5; only in the experimental channel, as an alpha version, before that |
| ReferenceGrant | `v1beta1` | before 1.3; `v1` was added in 1.5 |

TCPRoute and UDPRoute exist as well. They are left out because the book's examples use an alpha version.

## Good to know

- The CRDs are not part of Kubernetes. Install them, or a controller that brings them, first.
- **If you use the HTTP-to-HTTPS redirect, add `sectionName: https` to your other routes.** Without it they also
  attach to the HTTP listener and keep answering over plain HTTP.
- If a route does not work, look at its status. `Accepted: False` means the Gateway refused it;
  `ResolvedRefs: False` means a Service is missing or a ReferenceGrant is needed.
- Controllers support different optional features. Check the documentation of yours for mirroring, rewrites
  and regular expressions.

## Commands

```shell
kubectl get gatewayclass
kubectl get gateway,httproute -A
kubectl describe httproute shop
kubectl get crd gateways.gateway.networking.k8s.io -o yaml | grep bundle-version
```
