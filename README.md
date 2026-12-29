# Kubernetes manifest reference

Short, commented manifests for everyday Kubernetes work, grouped by topic. Topics 00–12 follow the
examples of *Kubernetes in Action, 2nd Edition* by Marko Lukša
([book repository](https://github.com/luksa/kubernetes-in-action-2nd-edition)). Topics 13–17 add subjects that
repository has no examples for.

## Find a manifest

| I want to… | Go to |
|---|---|
| Start a local cluster to try things out | [00-local-cluster](00-local-cluster/) |
| Run a container, add health checks, an init container or a sidecar | [01-pods](01-pods/) |
| Create a namespace, label objects, choose nodes | [02-namespaces-labels-scheduling](02-namespaces-labels-scheduling/) |
| Pass settings and secrets to an application | [03-configuration](03-configuration/) |
| Mount files, share scratch space between containers | [04-volumes](04-volumes/) |
| Keep data after a Pod is gone, take snapshots | [05-persistent-storage](05-persistent-storage/) |
| Give Pods a stable address, inside or outside the cluster | [06-services](06-services/) |
| Route HTTP by host and path with Ingress | [07-ingress](07-ingress/) |
| Route HTTP, gRPC or TLS with the newer Gateway API | [08-gateway-api](08-gateway-api/) |
| Run a stateless application and update it safely | [09-deployments](09-deployments/) |
| Run replicas that each have their own name and disk | [10-statefulsets](10-statefulsets/) |
| Run one Pod on every node | [11-daemonsets](11-daemonsets/) |
| Run a task once, in parallel or on a schedule | [12-jobs-and-cronjobs](12-jobs-and-cronjobs/) |
| Control who and what may use the Kubernetes API | [13-rbac](13-rbac/) |
| Control which Pods may talk to each other | [14-network-policies](14-network-policies/) |
| Scale with the load | [15-autoscaling](15-autoscaling/) |
| Stay available while nodes are drained or upgraded | [16-disruption-budgets](16-disruption-budgets/) |
| Limit what a namespace or container can use | [17-quotas-and-limits](17-quotas-and-limits/) |

## Before you apply anything

1. **Check which cluster you are talking to.** No manifest names a cluster, and most name no
   namespace, so they go wherever `kubectl` currently points.

   ```shell
   kubectl config current-context
   ```

2. Replace the values marked `CHANGE ME`. Host names under `example.com` are placeholders too.
3. Check the file against the cluster without creating anything:

   ```shell
   kubectl apply --dry-run=server -f 09-deployments/deployment.yaml
   ```

4. See what would change compared to what is running:

   ```shell
   kubectl diff -f 09-deployments/deployment.yaml
   ```

The files in `14-network-policies` and `17-quotas-and-limits`, and most in `13-rbac`, name the namespace `demo`,
because they can disturb whatever else runs in a namespace. Create it with
[namespace.yaml](02-namespaces-labels-scheduling/namespace.yaml), or change the name.

Apply single files, not whole directories. Many files are alternatives to each other and reuse
the same names.

## Conventions

- The sample application is `web`: labelled `app: web`, listening on container port 8080, which is
  named `http`. The Services in `06-services` select that label, so they work with the Pods in
  `01-pods` and the Deployments in `09-deployments`.
- Comments explain why a field is there. Commented-out fields are useful options.
- Fields that need a recent Kubernetes version say so.

## How this relates to the book

- The manifests are **newly written, not copied**. The book's repository has no licence file, and its
  manifests are tied to the book's own Kiada application. These use public images instead.
- The READMEs of 00–12 link to the matching examples in the book's repository. Those of 13–17 link to the
  Kubernetes documentation.
- A few things were updated or added: EndpointSlice instead of Endpoints, `trafficDistribution`
  instead of the topology hints annotation, newer Gateway API versions, resource settings and
  container security settings.
- The book's repository has code for chapters 2, 3 and 5–18. RBAC, NetworkPolicy, autoscaling,
  disruption budgets and quotas have no examples there, so 13–17 are based on the Kubernetes documentation.

## What has been tested

Every manifest except the kind configuration was checked against the published API schemas. Most were also run on kind
with Kubernetes 1.34, where Pods, storage, Services, rollouts, Jobs, RBAC, network policies (with Calico), CPU
autoscaling, disruption budgets and quotas behaved as described. Gateway API routes ran on Envoy Gateway, and Ingress
on ingress-nginx.

These were **not fully tested**, because they need something the test cluster did not have:

| File | What was missing |
|---|---|
| `storageclass.yaml`, `pvc-shared-rwx.yaml`, `volume-snapshot.yaml`, `pvc-from-snapshot.yaml` | A cloud storage driver |
| `service-loadbalancer.yaml` | A cloud provider; no external address was assigned |
| `service-external-endpoints.yaml` | A real server behind the addresses |
| `service-traffic-locality.yaml` | Several zones, for the same-zone preference |
| `hpa-custom-metrics.yaml`, `vpa-recommend-only.yaml` | A metrics adapter and the VPA add-on |
| `pod-image-pull-secret.yaml`, `job-work-queue.yaml` | Your own image and registry |
| `grpcroute.yaml` | A gRPC server; the route was accepted, but no call was made |

## Find any field

```shell
kubectl explain deployment.spec.strategy --recursive
kubectl api-resources
```
