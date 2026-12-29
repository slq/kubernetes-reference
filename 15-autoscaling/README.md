# Autoscaling

Let Kubernetes adjust to the load. There are three levels:

| Level | Changes | Part of Kubernetes? |
|---|---|---|
| Horizontal Pod Autoscaler (HPA) | The number of Pods | Yes, but it needs a source of metrics |
| Vertical Pod Autoscaler (VPA) | CPU and memory requests of the Pods | No, an add-on |
| Node autoscaler | The number of nodes | No; Cluster Autoscaler, Karpenter or your cloud provider |

The book's repository has no examples for this topic. The links go to the Kubernetes documentation instead.

| File | Use it for | Documentation |
|---|---|---|
| [hpa-cpu.yaml](hpa-cpu.yaml) | Most stateless applications; start here | [Horizontal autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) |
| [hpa-scaling-behavior.yaml](hpa-scaling-behavior.yaml) | Fast growth and slow shrinking, several metrics | same page |
| [hpa-custom-metrics.yaml](hpa-custom-metrics.yaml) | Scaling on requests or queue length | same page |
| [vpa-recommend-only.yaml](vpa-recommend-only.yaml) | Finding good values for requests | [Vertical autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/) |

The Deployment `orders` in `hpa-custom-metrics.yaml` is a placeholder; replace it with your own.

## How the HPA decides

1. Every 15 seconds it reads the metrics of all Pods.
2. It calculates: `wanted Pods = current Pods × current value ÷ target value`, rounded up.
3. It does nothing if the value is within 10% of the target.
4. It applies the limits in `behavior`, `minReplicas` and `maxReplicas`.

Example: 4 Pods at 90% CPU with a target of 60% gives 4 × 90 ÷ 60 = 6 Pods.

## Good to know

- **The percentage is relative to the CPU request.** Without a request the HPA shows `<unknown>` and does nothing.
- **Remove `replicas` from the Deployment file.** Otherwise every `kubectl apply` resets the number of Pods. When you
  remove it from an existing Deployment, the count can drop to 1 for a moment; see the
  [migration notes](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/).
- Do not let the HPA and the VPA both act on CPU or memory of the same Pods.
- New Pods need room. Without a node autoscaler they stay `Pending` when the cluster is full.
- CPU is a poor signal for applications that mostly wait, such as queue workers. Use queue length there.
- metrics-server is missing on a plain kind cluster. Check with `kubectl top pods`.

## Commands

```shell
kubectl top pods
kubectl get hpa web --watch
kubectl describe hpa web
```
