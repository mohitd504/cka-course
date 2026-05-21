# Week 3 — Cluster Lifecycle & Upgrades

**Goal:** Upgrade a cluster one minor version with zero workload disruption. Understand drain/cordon, version skew, and certificate rotation.

**Est. time:** 7 hours.

---

## 1. Why upgrades matter on the exam

Cluster upgrades are a near-guaranteed CKA task. The pattern is always the same:

1. Upgrade the control plane.
2. Upgrade the kubelet on the control plane.
3. Upgrade each worker, one at a time, draining first.

Memorize the order. Reverse it and you brick the cluster.

## 2. The version skew rules

These are tested. Learn them.

- `kubectl` can be ±1 minor version from the apiserver.
- `kubelet` and `kube-proxy` can be **one minor version behind** the apiserver, never ahead.
- You can never skip a minor version. To go from 1.28 → 1.30, you must go 1.28 → 1.29 → 1.30.

## 3. Upgrade the control plane

On the control plane node:

```bash
# Find the next available patch in the new minor
sudo apt update
sudo apt-cache madison kubeadm | head

# Unhold and install the new kubeadm
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm=1.30.1-1.1
sudo apt-mark hold kubeadm

# Verify
kubeadm version

# Plan the upgrade — kubeadm checks compatibility
sudo kubeadm upgrade plan

# Apply
sudo kubeadm upgrade apply v1.30.1
```

`kubeadm upgrade apply` rewrites the static pod manifests in `/etc/kubernetes/manifests/`. The kubelet restarts the control plane pods one at a time. The cluster stays available throughout.

Then upgrade the kubelet on this same node:

```bash
# Drain the node so workloads move off (you'll see this pattern again)
kubectl drain <controlplane-name> --ignore-daemonsets

sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.30.1-1.1 kubectl=1.30.1-1.1
sudo apt-mark hold kubelet kubectl

sudo systemctl daemon-reload
sudo systemctl restart kubelet

kubectl uncordon <controlplane-name>
```

## 4. Upgrade each worker

On each worker, **one at a time**:

```bash
# From the control plane:
kubectl drain <worker-name> --ignore-daemonsets --delete-emptydir-data
```

`drain` cordons the node (marks it unschedulable) and evicts the pods. `--ignore-daemonsets` is required because DaemonSet pods can't be evicted — they live on every node. `--delete-emptydir-data` lets it evict pods using `emptyDir` volumes (data is lost; that's the point).

On the worker:

```bash
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm=1.30.1-1.1
sudo apt-mark hold kubeadm

sudo kubeadm upgrade node

sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.30.1-1.1 kubectl=1.30.1-1.1
sudo apt-mark hold kubelet kubectl

sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

Back on the control plane:

```bash
kubectl uncordon <worker-name>
kubectl get nodes -o wide   # confirm the new version
```

## 5. Drain, cordon, uncordon — the trio

These three commands appear everywhere — upgrades, maintenance, failed disk.

| Command | What it does |
| --- | --- |
| `kubectl cordon <node>` | Marks the node `SchedulingDisabled`. New pods won't land. Existing pods stay. |
| `kubectl drain <node>` | Cordons **and** evicts existing pods (respecting PodDisruptionBudgets). |
| `kubectl uncordon <node>` | Re-enables scheduling. |

Useful flags:

```bash
kubectl drain node1 \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --force \                          # evict standalone pods (no controller)
  --grace-period=30 \
  --timeout=5m
```

## 6. Certificate management

Cluster certs in `/etc/kubernetes/pki/` expire after **1 year** by default. `kubeadm upgrade apply` rotates them automatically — one of the unsung reasons to upgrade.

Manual operations:

```bash
sudo kubeadm certs check-expiration       # what's expiring and when
sudo kubeadm certs renew all              # rotate everything
sudo kubeadm certs renew apiserver        # one at a time

# After renewing, restart the affected static pods by deleting their containers,
# or just move the manifest out and back:
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/
sleep 20
sudo mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/
```

For your own kubeconfig (`~/.kube/config`) — after renewing the cluster certs, you may need to regenerate the admin kubeconfig:

```bash
sudo kubeadm kubeconfig user --client-name=admin --org=system:masters > ~/.kube/config
```

## 7. Common pitfalls

- **Skipped minor versions.** `kubeadm` will refuse; the right move is to upgrade through every minor sequentially.
- **Forgot to upgrade `kubelet`.** Control plane is on 1.30, kubelets still on 1.29 — works for now but blocks the next upgrade.
- **`apt upgrade` instead of `apt install <version>`.** You jump too far. Always pin the exact version.
- **Drained without `--ignore-daemonsets`.** Command hangs because DaemonSet pods can't be evicted.
- **Uncordoned the wrong node** and put workloads back on a node you were retiring.

## 8. Check yourself

1. What's the exact sequence to upgrade a 1-control-plane, 2-worker cluster?
2. What does `kubeadm upgrade plan` actually check?
3. Why does `drain` need `--ignore-daemonsets`?
4. Where do cluster certificates live, and how often do they expire?
5. The apiserver won't start after a manifest edit. Where do you look first?

## 9. Labs

- [Lab 04](../labs/README.md) — upgrade a cluster one minor version using kubeadm.
- [Lab 05](../labs/README.md) — rotate cluster certs.
