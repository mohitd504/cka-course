# Week 2 — Cluster Install with kubeadm

**Goal:** Bootstrap a real Kubernetes cluster from scratch on two Linux machines using `kubeadm`. By the end you understand every component that gets installed and why.

**Est. time:** 8 hours.

---

## 1. What is kubeadm?

`kubeadm` is the official tool for bringing up a cluster. It does not provision machines, install a CNI, or manage upgrades automatically — it just lays down a conformant control plane and gives you `join` tokens for workers.

Three commands cover 95% of what you need:

```bash
kubeadm init      # bootstrap the first control plane
kubeadm join      # add a worker (or another control plane)
kubeadm upgrade   # upgrade an existing cluster
```

## 2. Pre-flight on every node

Same steps on **every machine** — control plane and workers. Do this once and bake it into an image if you can.

### Disable swap

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

### Load kernel modules

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

### Sysctl for networking

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

### Install containerd

```bash
sudo apt-get update
sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
# Switch cgroup driver to systemd (matches kubelet default):
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
```

### Install kubeadm, kubelet, kubectl

```bash
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl   # prevent unintended upgrades
```

`apt-mark hold` is critical. An accidental `apt upgrade` that jumps two minor versions will break your cluster.

## 3. Bootstrap the control plane

On the control plane node only:

```bash
sudo kubeadm init \
  --pod-network-cidr=192.168.0.0/16 \
  --apiserver-advertise-address=$(hostname -I | awk '{print $1}')
```

When it finishes, kubeadm prints two things you need:

1. A `mkdir -p ~/.kube && cp /etc/kubernetes/admin.conf ...` block. Run it so `kubectl` works for your user.
2. A `kubeadm join ... --token ... --discovery-token-ca-cert-hash ...` line. Copy it; you'll need it on the workers.

### Install a CNI

The cluster has no pod network until you install one. Pick **one** CNI per cluster.

Calico (most common on the exam):

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml
```

Wait for CoreDNS to leave `Pending` and become `Running`:

```bash
watch kubectl get pods -n kube-system
```

If CoreDNS stays Pending, your CNI didn't install correctly.

## 4. Join the workers

On each worker:

```bash
sudo kubeadm join <control-plane-ip>:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

If you lost the join command:

```bash
# On the control plane:
kubeadm token create --print-join-command
```

Verify on the control plane:

```bash
kubectl get nodes -o wide
```

All nodes should be `Ready`. If a node is `NotReady`, look at the kubelet on that node:

```bash
systemctl status kubelet
journalctl -u kubelet -n 100 --no-pager
```

## 5. What did kubeadm actually do?

Knowing this matters for troubleshooting and the exam.

- Generated PKI in `/etc/kubernetes/pki/` (cluster CA, apiserver cert, etcd certs, etc.).
- Wrote **static pod manifests** to `/etc/kubernetes/manifests/`. The kubelet watches that directory and runs anything you drop there as a Pod — that's how the control plane components come up.
- Created the `admin.conf`, `controller-manager.conf`, `scheduler.conf`, `kubelet.conf` kubeconfigs in `/etc/kubernetes/`.
- Bootstrapped etcd as another static pod (single-node by default).
- Created the `kube-system` namespace and the standard service accounts, RBAC roles, and CoreDNS deployment.

Look at the manifests:

```bash
sudo ls /etc/kubernetes/manifests/
sudo cat /etc/kubernetes/manifests/kube-apiserver.yaml | less
```

> **Exam-relevant:** to "fix the kube-apiserver", you edit the file in `/etc/kubernetes/manifests/`. The kubelet picks it up automatically — no `systemctl restart` needed.

## 6. RBAC essentials

`kubeadm` sets up RBAC out of the box. You need to know the four resources:

| Resource | Scope | What it is |
| --- | --- | --- |
| **Role** | namespaced | a list of allowed verbs on resources |
| **ClusterRole** | cluster-wide | same idea, cluster-scoped |
| **RoleBinding** | namespaced | binds a Role to a user/group/ServiceAccount |
| **ClusterRoleBinding** | cluster-wide | binds a ClusterRole cluster-wide |

Quick imperative recipe:

```bash
k create role pod-reader --verb=get,list,watch --resource=pods $do
k create rolebinding read-pods --role=pod-reader --serviceaccount=team-a:dev $do
```

Test permissions with `auth can-i`:

```bash
k auth can-i list pods --as=system:serviceaccount:team-a:dev -n team-a
```

## 7. Common pitfalls

- **Swap still enabled.** `kubeadm init` refuses to start. Run `swapoff -a` and remove the fstab line.
- **Mismatched cgroup driver.** kubelet uses `systemd`, containerd uses `cgroupfs` → kubelet won't start. Fix containerd's `SystemdCgroup = true`.
- **Forgot `apt-mark hold`.** An unrelated `apt upgrade` jumps you to a new minor version and the cluster breaks.
- **Pod CIDR clashes with host network.** Default Calico is `192.168.0.0/16`. If your VMs are on `192.168.1.0/24`, pick a different `--pod-network-cidr`.
- **Joining workers before the CNI is installed.** They'll join but stay `NotReady` forever — until the CNI lands.

## 8. Check yourself

1. List every step you'd run on a fresh Ubuntu host before `kubeadm init`.
2. Where do static pod manifests live? Who reads them?
3. How do you regenerate a lost join command?
4. What's the difference between a Role and a ClusterRole?
5. Your node is `NotReady`. Name three log sources you'd check.

## 9. Labs

- [Lab 02](../labs/README.md) — install a 2-node cluster with kubeadm.
- [Lab 03](../labs/README.md) — add another worker.
- [Lab 07](../labs/README.md) — create RBAC roles and bindings.
