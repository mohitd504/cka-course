# Week 1 — Kubernetes Fundamentals Refresher

**Goal:** Refresh the mental model — what Kubernetes is, what lives in the control plane vs the nodes, and what `kubectl` is actually doing when you run it.

**Est. time:** 6 hours.

---

## 1. What problem does Kubernetes solve?

You have containers. Containers die, scale up, scale down, get rescheduled, need to talk to each other, need configs, need storage, need to be exposed to the outside world. Doing that by hand on tens or hundreds of machines is impossible.

Kubernetes is a **declarative API + control loops** that takes your description of "what should be running" and continuously reconciles the cluster toward that state.

You write:
```yaml
replicas: 3
image: nginx:1.27
```

Kubernetes ensures: 3 nginx pods are running at version 1.27, restarting and rescheduling them when they fail.

## 2. Cluster anatomy

A Kubernetes cluster has **control plane nodes** (the brain) and **worker nodes** (the muscle). On a single-node setup like `kind` or `minikube`, both run on the same machine.

### Control plane components

| Component | Job | Where it runs |
| --- | --- | --- |
| **kube-apiserver** | Front door — the only thing that talks to etcd. Validates and serves the REST API. | static pod on control plane |
| **etcd** | Key-value store. The cluster's source of truth. | static pod, ideally on dedicated nodes for HA |
| **kube-scheduler** | Watches for Pods with no node assigned, picks a node. | static pod on control plane |
| **kube-controller-manager** | Runs the controllers (Deployment, ReplicaSet, Node, Job, etc.). | static pod on control plane |
| **cloud-controller-manager** | Cloud-specific glue (load balancers, routes). | only on cloud-managed clusters |

### Worker node components

| Component | Job |
| --- | --- |
| **kubelet** | The node agent. Talks to the API server, runs containers via the container runtime, reports node + pod status. |
| **kube-proxy** | Programs the node's network rules (iptables / IPVS / nftables) so Services route to backing Pods. |
| **container runtime** | Actually runs containers (containerd, CRI-O). |

> **Mental model:** `kubectl` → `kube-apiserver` → writes to `etcd` → controllers and the scheduler watch the API → kubelets pull their assigned work → containers run.

## 3. The kubectl basics

`kubectl` is a thin client over the REST API. Every command translates into HTTP against the API server.

### Verbs you'll use 90% of the time

```bash
k get <kind>                     # list
k describe <kind> <name>         # detailed view including events
k create -f file.yaml            # create from manifest
k apply -f file.yaml             # create or patch (declarative)
k delete <kind> <name>           # remove
k edit <kind> <name>             # open server-side manifest in $EDITOR
k logs <pod> [-c container]      # container stdout/stderr
k exec -it <pod> -- /bin/sh      # shell into a container
k explain <kind>[.<field>]       # docs for a resource, no internet needed
```

### Output formats that matter

```bash
k get pods -o wide                                   # extra columns (node, IP)
k get pod nginx -o yaml                              # full manifest
k get pods -o jsonpath='{.items[*].spec.nodeName}'   # surgical extraction
k get pods -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName
```

`-o yaml` and `-o jsonpath` will appear repeatedly on the exam.

### Contexts and namespaces

A **kubeconfig** is a file (`~/.kube/config`) that holds clusters, users, and contexts. A **context** binds a cluster + user + namespace.

```bash
k config get-contexts                  # list
k config use-context k8s-cluster-2     # switch the active context
k config set-context --current --namespace=team-a  # pin a default namespace
```

> **Exam habit:** every task tells you which context to switch to. The first command of every task is `kubectl config use-context <name>`. Forgetting this is the most common way to fail a task.

## 4. The API object model

Everything in Kubernetes is an object with the same shape:

```yaml
apiVersion: apps/v1   # which API group + version
kind: Deployment       # what type of object
metadata:
  name: web
  namespace: default
  labels:
    app: web
spec:                 # desired state — you write this
  replicas: 3
  selector: { matchLabels: { app: web } }
  template:
    metadata: { labels: { app: web } }
    spec:
      containers:
        - name: web
          image: nginx:1.27
status:               # actual state — the system writes this
  readyReplicas: 3
```

You write `spec`. Kubernetes writes `status`. Controllers are the loops trying to make `status` match `spec`.

### Namespaces

Namespaces partition most resources (Pods, Services, Deployments, ConfigMaps, Secrets, PVCs). They do **not** partition cluster-scoped resources (Nodes, PersistentVolumes, ClusterRoles, StorageClasses).

```bash
k get ns                          # list namespaces
k -n kube-system get pods         # operate inside a namespace
k get pods -A                     # all namespaces
```

### Labels and selectors

Labels are arbitrary key-value pairs. Selectors are how Services, Deployments, NetworkPolicies, etc. target sets of objects.

```bash
k get pods -l app=web,tier=frontend
k label pod nginx tier=frontend
k label pod nginx tier-          # remove the label
```

## 5. Generating YAML imperatively

You should almost never type a full manifest from scratch on the exam. Use the imperative commands to **scaffold**, then edit.

```bash
# A pod
k run nginx --image=nginx:1.27 $do > pod.yaml

# A deployment
k create deployment web --image=nginx:1.27 --replicas=3 $do > deploy.yaml

# A service in front of an existing deployment
k expose deployment web --port=80 --target-port=8080 $do > svc.yaml

# A configmap from literals
k create configmap app-cfg --from-literal=ENV=prod $do > cm.yaml
```

(`$do` is the `--dry-run=client -o yaml` env var you set in your aliases.)

## 6. Common pitfalls

- **Wrong namespace.** `k get pods` returns nothing because you're in `default`. Always check with `k config view --minify`.
- **Wrong context.** You "fixed" the problem on the wrong cluster. Switch contexts before every task.
- **YAML indentation.** Two spaces. Never tabs. A single bad indent breaks the whole manifest.
- **`create` vs `apply`.** `create` fails if the object exists. `apply` updates it. Default to `apply` for declarative work.

## 7. Check yourself

Without looking back:

1. Name every control plane component and what it does.
2. What happens, in order, when you run `kubectl apply -f deploy.yaml`?
3. Which resources are cluster-scoped vs namespaced?
4. How do you get just the node names of all pods labeled `app=web`?
5. How do you generate a Pod manifest without writing YAML by hand?

If any answer takes more than 10 seconds, re-read the relevant section.

## 8. Lab for this week

[`labs/lab-01-local-cluster.md`](../labs/README.md) — spin up a 3-node `kind` cluster, explore it, run `kubectl` from end to end.

## 9. Reading list

- Kubernetes docs → Concepts → Overview, Cluster Architecture, Objects
- `kubectl explain` for every kind you encounter this week
