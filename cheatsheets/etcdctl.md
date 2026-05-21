# etcdctl cheat sheet

> Always set `ETCDCTL_API=3`.

## Env vars (set once, reuse)

```bash
export ETCDCTL_API=3
export ETCDCTL_ENDPOINTS=https://127.0.0.1:2379
export ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt
export ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt
export ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key
```

Then commands shorten dramatically:

```bash
sudo -E etcdctl member list -w table
sudo -E etcdctl endpoint status --cluster -w table
sudo -E etcdctl endpoint health
```

## Snapshot save

```bash
sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/snap.db
```

Inspect the snapshot:

```bash
sudo ETCDCTL_API=3 etcdctl snapshot status /opt/snap.db -w table
```

## Snapshot restore — the 4-step recipe

1. **Stop the control plane** (move static pod manifests aside):

```bash
sudo mv /etc/kubernetes/manifests/etcd.yaml /tmp/
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/
```

2. **Restore to a new data dir**:

```bash
sudo ETCDCTL_API=3 etcdctl snapshot restore /opt/snap.db \
  --data-dir=/var/lib/etcd-restore
```

3. **Update etcd.yaml** so `--data-dir` and the matching `hostPath` volume point at `/var/lib/etcd-restore`.

4. **Restart the control plane**:

```bash
sudo mv /tmp/etcd.yaml /etc/kubernetes/manifests/
sudo mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/
```

The kubelet picks both up within ~20 seconds.

## Membership

```bash
sudo -E etcdctl member list -w table
sudo -E etcdctl member remove <id>
sudo -E etcdctl member add <name> --peer-urls=https://<ip>:2380
```

## Health

```bash
sudo -E etcdctl endpoint health
sudo -E etcdctl endpoint status --cluster -w table
```

## Where things live

| Path | What |
| --- | --- |
| `/etc/kubernetes/manifests/etcd.yaml` | Static pod manifest |
| `/var/lib/etcd` | Data dir |
| `/etc/kubernetes/pki/etcd/` | TLS certs |
