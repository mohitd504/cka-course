# Week 5 — Workloads: Pods to StatefulSets

**Goal:** Master the workload API objects — when to use each, how they relate, and the imperative commands that scaffold them.

**Est. time:** 8 hours.

---

## 1. The workload zoo

| Object | Purpose | Typical use |
| --- | --- | --- |
| **Pod** | The atomic unit. One or more containers sharing network + storage. | Almost never created directly. |
| **ReplicaSet** | Keeps N copies of a Pod running. | Almost never created directly — Deployment manages it. |
| **Deployment** | Declarative rollout of stateless apps with rolling updates and rollback. | The default for web/API services. |
| **DaemonSet** | Runs one Pod per node. | Log collectors, node-level agents, network plugins. |
| **StatefulSet** | Ordered, named pods with stable identity and per-pod storage. | Databases, message queues, anything that cares which replica it is. |
| **Job** | Run to completion, once. | Database migrations, batch processing. |
| **CronJob** | Job on a schedule. | Backups, nightly reports. |

## 2. Pods

A Pod is a wrapper around one or more containers that share an IP, an IPC namespace, and any volumes you declare.

```yaml
apiVersion: v1
kind: Pod
metadata: { name: nginx }
spec:
  containers:
    - name: web
      image: nginx:1.27
      ports:
        - containerPort: 80
      resources:
        requests: { cpu: 100m, memory: 64Mi }
        limits:   { cpu: 250m, memory: 128Mi }
```

Imperative:

```bash
k run nginx --image=nginx:1.27 --port=80 $do > pod.yaml
```

### Multi-container patterns

Multiple containers in a Pod cooperate via shared volumes and `localhost`.

- **Sidecar.** A second container that augments the main one (log shipper, proxy).
- **Init container.** Runs to completion *before* the main containers start. Use for setup like waiting on a dependency or copying config in.

```yaml
spec:
  initContainers:
    - name: wait-for-db
      image: busybox
      command: ['sh', '-c', 'until nc -z db 5432; do sleep 2; done']
  containers:
    - name: app
      image: my-api:1.0
```

## 3. Deployments

A Deployment manages a ReplicaSet, which manages Pods. You almost always work at the Deployment level.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: web }
spec:
  replicas: 3
  selector: { matchLabels: { app: web } }
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata: { labels: { app: web } }
    spec:
      containers:
        - name: web
          image: nginx:1.27
          readinessProbe:
            httpGet: { path: /, port: 80 }
            initialDelaySeconds: 2
```

### Rolling update + rollback

```bash
k create deployment web --image=nginx:1.27 --replicas=3
k set image deployment/web web=nginx:1.28      # triggers rollout
k rollout status deployment/web                  # watch progress
k rollout history deployment/web                 # list revisions
k rollout undo deployment/web                    # roll back one
k rollout undo deployment/web --to-revision=2    # roll back to a specific revision
k rollout pause deployment/web                   # stop in-flight rollout
k rollout resume deployment/web
```

### Scaling

```bash
k scale deployment web --replicas=10
```

## 4. DaemonSets

One Pod per node, automatically maintained. The classic example is a log collector.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata: { name: node-exporter, namespace: monitoring }
spec:
  selector: { matchLabels: { app: node-exporter } }
  template:
    metadata: { labels: { app: node-exporter } }
    spec:
      tolerations:
        - operator: Exists      # run on every node, including tainted ones
      containers:
        - name: node-exporter
          image: prom/node-exporter:v1.7.0
```

> There's no `kubectl create daemonset`. Generate a Deployment manifest, then change `kind: Deployment` to `kind: DaemonSet` and drop the `replicas` field.

## 5. StatefulSets

Use StatefulSet when:

- pods need **stable network identities** (`web-0`, `web-1`, `web-2`) that survive restarts;
- pods need **per-pod persistent storage** that follows the pod;
- you need **ordered startup, scaling, and termination**.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: web }
spec:
  serviceName: "nginx"         # required — points to a headless service
  replicas: 3
  selector: { matchLabels: { app: nginx } }
  template:
    metadata: { labels: { app: nginx } }
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          volumeMounts:
            - { name: www, mountPath: /usr/share/nginx/html }
  volumeClaimTemplates:
    - metadata: { name: www }
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: standard
        resources: { requests: { storage: 1Gi } }
```

The `volumeClaimTemplates` block creates a unique PVC per pod (`www-web-0`, `www-web-1`, ...). Each PVC is bound to that pod for life.

A StatefulSet needs a paired **headless service** (`clusterIP: None`) so each pod gets a DNS name.

## 6. Jobs and CronJobs

A Job runs Pods until a target number complete successfully.

```yaml
apiVersion: batch/v1
kind: Job
metadata: { name: migrate-db }
spec:
  completions: 1
  parallelism: 1
  backoffLimit: 4               # how many times to retry before giving up
  template:
    spec:
      restartPolicy: OnFailure  # required for Jobs
      containers:
        - name: migrate
          image: my-migrator:1.0
```

A CronJob wraps a Job with a schedule.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: { name: nightly-backup }
spec:
  schedule: "0 2 * * *"
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: backup
              image: my-backup:1.0
```

Imperative:

```bash
k create job migrate-db --image=my-migrator:1.0 $do
k create cronjob nightly --image=my-backup:1.0 --schedule="0 2 * * *" $do
```

## 7. Self-healing — what Kubernetes does for free

- Crashed container → restarted by the kubelet (per `restartPolicy`).
- Pod lost (node failure, eviction) → recreated by its controller (Deployment, StatefulSet, etc.) on another node.
- A node going `NotReady` for > `node-monitor-grace-period` (default 40s) → its pods are marked for deletion and rescheduled.

What Kubernetes does **not** do for free:

- Restore data on emptyDir volumes — those die with the pod.
- Recover a "deleted" Deployment — the controller deletes the pods on purpose.

## 8. Common pitfalls

- **`restartPolicy` mismatch.** Deployments require `Always`. Jobs require `OnFailure` or `Never`. The defaults usually work; don't fight them.
- **Selector drift.** A Deployment's `spec.selector.matchLabels` must match `spec.template.metadata.labels`. Otherwise it'll create pods it can't manage.
- **Missing headless Service for a StatefulSet.** Pods come up but DNS is wrong.
- **Forgot `--record` (deprecated)** — use `kubectl annotate` or rely on `kubectl rollout history` with `change-cause` annotations.
- **CronJob timezone.** Cluster controller-manager interprets the schedule in its own TZ — usually UTC.

## 9. Check yourself

1. When do you use a StatefulSet vs a Deployment?
2. What does `maxSurge: 1, maxUnavailable: 0` mean for a 3-replica Deployment?
3. Why do StatefulSets need a headless Service?
4. What's the difference between an init container and a sidecar?
5. Roll back a Deployment to its previous version in one command.

## 10. Labs

- [Lab 09](../labs/README.md) — rollout + rollback.
- [Lab 13](../labs/README.md) — DaemonSet for a log collector.
- [Lab 15](../labs/README.md) — multi-container Pod with a sidecar.
