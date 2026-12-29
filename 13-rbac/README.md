# RBAC

Role-based access control decides who may do what in the Kubernetes API. It has three parts:

1. A **subject**: a user, a group or a ServiceAccount (an identity for programs).
2. A **role**: a list of allowed actions. `Role` covers one namespace, `ClusterRole` can cover all of them.
3. A **binding** that gives the role to the subject.

The book's repository has no examples for this topic. The links go to the Kubernetes documentation instead.

| File | Use it for | Documentation |
|---|---|---|
| [app-service-account.yaml](app-service-account.yaml) | An application that calls the Kubernetes API | [Service accounts](https://kubernetes.io/docs/concepts/security/service-accounts/) |
| [pod-no-api-token.yaml](pod-no-api-token.yaml) | An application that does not | [Configure service accounts](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/) |
| [team-access.yaml](team-access.yaml) | Giving people rights in one namespace | [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) |
| [cluster-wide-reader.yaml](cluster-wide-reader.yaml) | Reading nodes, or objects in all namespaces | [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) |
| [ci-deployer.yaml](ci-deployer.yaml) | A deployment pipeline | [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) |

## Which combination?

| Role kind | Binding kind | Where the rights apply |
|---|---|---|
| Role | RoleBinding | One namespace |
| ClusterRole | RoleBinding | One namespace; good for reusing a role |
| ClusterRole | ClusterRoleBinding | The whole cluster |

## Good to know

- **Rights only add up.** There is no deny rule. To take something away, change or remove a binding.
- **Whoever can create Pods can read the Secrets of that namespace**, by mounting them. Treat that right with care.
- `list` on Secrets shows their contents as well, not only the names.
- Avoid `"*"`. It also covers kinds that are added later.
- The rights `escalate`, `bind` and `impersonate` let someone gain more rights than they have.
- Every namespace has a ServiceAccount named `default`. Do not give it rights, because every Pod without its own
  account uses it.
- Cloud clusters connect their own users to these groups. How that works depends on the provider.

## Commands

```shell
kubectl auth can-i create deployments -n demo
kubectl auth can-i --list -n demo
kubectl auth can-i get secrets/web-secret -n demo --as=system:serviceaccount:demo:config-watcher
kubectl auth whoami
kubectl get rolebinding,clusterrolebinding -A -o wide
kubectl describe clusterrole edit
kubectl api-resources -o wide
```
