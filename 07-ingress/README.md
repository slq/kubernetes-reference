# Ingress

An Ingress routes HTTP and HTTPS from outside to Services, by host name and path. The object does nothing
by itself: the cluster needs an **ingress controller**.

| File | Use it for | Book example |
|---|---|---|
| [ingress-host-and-path.yaml](ingress-host-and-path.yaml) | Several hosts and paths behind one address | [ing.kiada.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter12/ing.kiada.yaml), [ing.kiada.defaultBackend.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter12/ing.kiada.defaultBackend.yaml) |
| [ingress-tls.yaml](ingress-tls.yaml) | HTTPS with your certificate | [ing.kiada.tls.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter12/ing.kiada.tls.yaml) |
| [ingress-nginx-sticky-sessions.yaml](ingress-nginx-sticky-sessions.yaml) | Keeping a client on one Pod | [ing.kiada.affinity-nginx.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter12/ing.kiada.affinity-nginx.yaml) |
| [ingress-nginx-tls-passthrough.yaml](ingress-nginx-tls-passthrough.yaml) | Ending TLS in the Pod | [ing.kiada-ssl-passthrough.nginx.yaml](https://github.com/luksa/kubernetes-in-action-2nd-edition/blob/master/Chapter12/ing.kiada-ssl-passthrough.nginx.yaml) |

The Services `orders` and `secure-app` are placeholders; replace them with your own.

## Ingress or Gateway API?

- **For new setups, prefer the [Gateway API](../08-gateway-api/).** It covers traffic splitting, header changes
  and redirects without controller-specific annotations.
- **The community ingress-nginx controller is retired.** Maintenance was announced to end in March 2026, with no
  security fixes after that ([notice](https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)). The two
  `ingress-nginx-*` files are here for existing clusters. The Ingress API itself is not affected.

## Good to know

- `Prefix` matches whole path parts: `/shop` matches `/shop/cart`, but not `/shopping`.
- The TLS Secret must be in the same namespace as the Ingress, and so must the Services.
- With ingress-nginx, `defaultBackend` catches unknown paths of the listed hosts. Unknown hosts still get a 404.
- Annotations belong to one controller. Others ignore them without an error.

## Commands

```shell
kubectl get ingressclass
kubectl get ingress
kubectl describe ingress shop
curl --resolve shop.example.com:80:127.0.0.1 http://shop.example.com/
```
