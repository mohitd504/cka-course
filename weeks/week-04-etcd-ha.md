# Week 4 — etcd Backup, Restore & High Availability

**Goal:** Take an etcd snapshot, simulate a disaster, restore the cluster from the snapshot. Understand the HA topology options.

**Est. time:** 6 hours.

---

## 1. Why etcd matters

etcd is the cluster's source of truth. Every object — Deployments, Secrets, ConfigMaps, Nodes — lives in etcd. If etcd is gone, the cluster is gone.

There's a near-100% chance you'll get an **etcd snapshot or restore** task on the exam.

## 2. Find your etcd

In a kubeadm cluster, etcd is a static pod. Inspect it:

```bash
kubectl -n kube-system get pods | grep etcd
kubectl -n kube-system describe pod etcd-<controlplane>
sudo cat /etc/kubernetes/manifests/etcd.yaml
```

The manifest tells you everything: the data dir, the listen URLs, the TLS cert paths.

Common defaults:

| Setting | Default path |
| --- | --- |
| Data dir | `/var/lib/etcd` |
| Client URL | `https://127.0.0.1:2379` |
| CA cert | `/etc/kubernetes/pki/etcd/ca.crt` |
| Client cert | `/etc/kubernetes/pki/etcd/server.crt` |
| Client key | `/etc/kubernetes/pki/etcd/server.key` |

## 3. Snapshot

`etcdctl` is the CLI. You almost always run it inside the etcd container or from a host that has the binary installed. The exam terminal has `etcdctl`.

Critical: set `ETCDCTL_API=3`. The v2 API is different.

```bash
sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/etcd-backup.db
```

Verify:

```bash
sudo ETCDCTL_API=3 etcdctl snapshot status /opt/etcd-backup.db -w table
```

You'll see hash, total keys, total size — sanity check that the snapshot is valid.

## 4. Restore

Restoring rebuilds the data directory from a snapshot. The cluster must be **stopped** while you restore.

### Step 1: stop the static pods

The trick: kubeadm runs etcd as a static pod, so the kubelet keeps restarting it. To take etcd down, move the manifest out:

```bash
sudo mv /etc/kubernetes/manifests/etcd.yaml /tmp/
# Optionally move kube-apiserver too — it won't be useful without etcd
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/
```

### Step 2: restore to a new data dir

Never restore on top of the live data dir. Restore into a new directory and repoint etcd at it.

```bash
sudo ETCDCTL_API=3 etcdctl snapshot restore /opt/etcd-backup.db \
  --data-dir=/var/lib/etcd-restore
```

### Step 3: point etcd at the restored data

Edit the manifest you moved aside:

```bash
sudo vim /tmp/etcd.yaml
```

Change the `--data-dir` flag and the matching `hostPath` volume from `/var/lib/etcd` to `/var/lib/etcd-restore`.

### Step 4: put the manifests back

```bash
sudo mv /tmp/etcd.yaml /etc/kubernetes/manifests/
sudo mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/
```

The kubelet picks them up within ~20 seconds.

### Step 5: verify

```bash
kubectl get nodes
kubectl get pods -A
```

Objects that existed at snapshot time are back. Objects created after the snapshot are gone.

## 5. The shorthand on the exam

Aliases inside the etcd container or via env:

```bash
export ETCDCTL_API=3
export ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt
export ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt
export ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key
export ETCDCTL_ENDPOINTS=https://127.0.0.1:2379

# now:
sudo -E etcdctl snapshot save /opt/snap.db
sudo -E etcdctl member list -w table
sudo -E etcdctl endpoint status -w table
```

## 6. High availability

For HA you want an **odd number** of etcd members — 3 is the sweet spot. Two topologies:

### Stacked (kubeadm default for HA)

Each control plane node also runs etcd. Simple, fewer machines.

```
ctrl1: apiserver + scheduler + cm + etcd
ctrl2: apiserver + scheduler + cm + etcd
ctrl3: apiserver + scheduler + cm + etcd
```

Bring up with `kubeadm init --control-plane-endpoint=<LB-VIP>:6443 --upload-certs`, then `kubeadm join --control-plane ...` on the others.

### External

etcd runs on dedicated machines, separate from the control plane. More resilient (an apiserver crash doesn't take etcd with it) but more moving parts.

You'd build the etcd cluster yourself (or via `etcdadm`) and point the apiservers at it via `--etcd-servers`.

The exam will not ask you to build HA from scratch — but it can ask you to **identify** the topology, find which member is the leader, list members, or back up one specific member.

```bash
sudo -E etcdctl member list -w table
sudo -E etcdctl endpoint status --cluster -w table
```

## 7. Common pitfalls

- **Forgot `ETCDCTL_API=3`.** Commands return cryptic errors. Set the env.
- **Restored on top of the live data dir** without stopping etcd. Data corruption.
- **Didn't update the `hostPath` volume.** etcd starts but still mounts the old data dir.
- **One snapshot only.** Set up a cron for daily snapshots in production; on the exam, expect them to ask you to snapshot to a specific path with specific filename.
- **Restoring with the wrong endpoints.** `restore` is offline — it doesn't talk to a running cluster — but `save` does. Don't confuse them.

## 8. Check yourself

1. Where does kubeadm put the etcd static pod manifest?
2. Write the full `etcdctl snapshot save` command including all flags.
3. Why must you restore into a new data dir?
4. What two manifests do you move out before restoring, and why?
5. How do you list etcd members and find the leader?

## 9. Labs

- [Lab 06](../labs/README.md) — full snapshot → delete → restore cycle.
