# Week 6 — Scheduling & Resource Management

**Goal:** Control where pods land and how much they can consume. Master taints, tolerations, affinity, requests, limits, and quotas.

**Est. time:** 7 hours.

---

## 1. How scheduling works (the 30-second version)

1. A Pod is created with no `spec.nodeName`.
2. The **scheduler** watches for such pods.
3. It runs a series of **filters** (does this node have enough CPU? Does it match the node selector?) and then **scores** the remaining nodes.
4. The highest-scoring node wins. The scheduler patches `spec.nodeName`.
5. The kubelet on that node sees the new assignment and runs the pod.

You influence scheduling by tweaking the inputs to the filters and scores.

## 2. nodeSelector — the simple one

```yaml
spec:
  nodeSelector:
    disktype: ssd
```

Only nodes with the label `disktype=ssd` are eligible.

Label nodes:

```bash
k label node worker-1 disktype=ssd
k label node worker-1 disktype-     # remove
```

## 3. Affinity and anti-affinity — the expressive one

Affinity is `nodeSelector` with full operators (`In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`) and two strengths: **required** and **preferred**.

### Node affinity

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values: ["us-east-1a", "us-east-1b"]
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 80
          preference:
            matchExpressions:
              - { key: disktype, operator: In, values: ["ssd"] }
```

`required` is a hard filter. `preferred` is a soft score.

`IgnoredDuringExecution` means the scheduler doesn't evict a running Pod if labels change later — it only matters when scheduling.

### Pod affinity / anti-affinity

Co-locate or spread pods relative to other pods.

```yaml
spec:
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - topologyKey: kubernetes.io/hostname
          labelSelector:
            matchLabels: { app: web }
```

This says: **don't schedule me onto a node that already runs a Pod labeled `app=web`**. Classic high-availability spread.

## 4. Taints and tolerations — the rejection one

A **taint** on a node says "no pods land here unless they explicitly tolerate me".

```bash
k taint node worker-1 dedicated=db:NoSchedule
k taint node worker-1 dedicated-                  # remove (note trailing dash)
```

The three effects:

| Effect | Behavior |
| --- | --- |
| `NoSchedule` | New pods without a matching toleration won't be scheduled here. |
| `PreferNoSchedule` | Scheduler tries to avoid this node, but will use it if necessary. |
| `NoExecute` | Same as `NoSchedule` **plus** evicts existing pods that don't tolerate it. |

A pod tolerates the taint with:

```yaml
spec:
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "db"
      effect: "NoSchedule"
```

> **Tolerations enable, they don't guarantee.** A toleration just makes the pod *eligible* — you still need affinity or a node selector if you want it to *prefer* that node.

> **Built-in taint:** kubeadm control plane nodes have `node-role.kubernetes.io/control-plane:NoSchedule` by default. That's why your workload doesn't land there.

## 5. Resource requests and limits

```yaml
containers:
  - name: app
    image: my-app:1.0
    resources:
      requests:
        cpu: "100m"        # 0.1 of one core
        memory: "128Mi"
      limits:
        cpu: "500m"
        memory: "256Mi"
```

| Term | Meaning |
| --- | --- |
| **request** | What the scheduler reserves on the node. Affects placement. |
| **limit** | The hard ceiling. CPU is throttled past the limit; memory past the limit gets the container OOMKilled. |

Three Quality of Service (QoS) classes flow from how you set these:

| QoS | Condition | Eviction priority |
| --- | --- | --- |
| **Guaranteed** | requests == limits for both CPU and memory | last to be evicted |
| **Burstable** | at least one request set, but not Guaranteed | middle |
| **BestEffort** | no requests or limits | first evicted under pressure |

## 6. Namespace-level controls

### LimitRange — defaults and bounds per object

```yaml
apiVersion: v1
kind: LimitRange
metadata: { name: defaults, namespace: team-a }
spec:
  limits:
    - type: Container
      default:        { cpu: "200m", memory: "256Mi" }   # applied if not set
      defaultRequest: { cpu: "100m", memory: "128Mi" }
      max:            { cpu: "1",    memory: "1Gi"   }   # max per container
      min:            { cpu: "50m",  memory: "64Mi"  }
```

### ResourceQuota — total cap per namespace

```yaml
apiVersion: v1
kind: ResourceQuota
metadata: { name: team-a-quota, namespace: team-a }
spec:
  hard:
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
    pods: "20"
    persistentvolumeclaims: "10"
    services.loadbalancers: "2"
```

Quotas reject creates that would exceed the cap. Pods without requests/limits will be rejected too — that's why you usually pair a `ResourceQuota` with a `LimitRange`.

## 7. PriorityClass — who gets evicted first

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata: { name: business-critical }
value: 100000
globalDefault: false
description: "Production workloads that should not be preempted."
```

Then in a Pod spec:

```yaml
spec:
  priorityClassName: business-critical
```

Under resource pressure, the scheduler may evict (preempt) lower-priority pods to make room for higher-priority ones.

## 8. Static pods

A static pod is a pod the **kubelet runs directly** from a manifest file on disk, without going through the API server. The control plane components are static pods.

To make one:

```bash
# On the node:
sudo cp my-pod.yaml /etc/kubernetes/manifests/
```

The kubelet picks it up within seconds. It appears in the API as a "mirror pod" so you can see it with `kubectl get pods`, but you can't delete it via the API — remove the manifest file to stop it.

## 9. Common pitfalls

- **Forgot the toleration on a DaemonSet** meant to run on the control plane. Default DaemonSets won't land there because of the taint.
- **Memory limit too low** → container OOMKilled in a loop. Check `kubectl describe pod` for the reason.
- **Quota rejects a Deployment's pods silently.** Look at the **ReplicaSet** events, not the Deployment's, to see the rejection.
- **`NoExecute` taint applied to a node that has critical pods without tolerations** → they all get evicted at once.

## 10. Check yourself

1. What's the difference between a taint and a node selector?
2. List the three taint effects and what each does.
3. How do you guarantee a Pod is QoS class Guaranteed?
4. A ResourceQuota requires requests, but the pod has none. What happens?
5. Where do you place a manifest to run it as a static pod?

## 11. Labs

- [Lab 10](../labs/README.md) — ResourceQuota + LimitRange.
- [Lab 11](../labs/README.md) — cordon, drain, nodeSelector / affinity.
- [Lab 12](../labs/README.md) — taint a node and create a toleration-only workload.
- [Lab 08](../labs/README.md) — static pod via the kubelet.
