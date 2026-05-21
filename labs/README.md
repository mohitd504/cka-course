# Labs — Hands-on Walkthroughs

26 labs covering every CKA topic. Each lab has a **goal**, **steps**, and **verification**. Type every command yourself — no copy-paste.

The labs assume:

- You have a cluster (kind for labs 1, 9-26 is fine; for labs 2-6 you want real VMs).
- You've set `alias k=kubectl` and `export do='--dry-run=client -o yaml'`.

---

## Lab 01 — Local cluster with kind

**Goal:** Stand up a 3-node cluster locally and explore it.

**Steps:**

```bash
# Install kind (if not already)
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.23.0/kind-linux-amd64
chmod +x kind && sudo mv kind /usr/local/bin/

# Cluster config: 1 control plane, 2 workers
cat > kind-cluster.yaml <<EOF
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF

kind create cluster --name cka --config kind-cluster.yaml
```

**Verify:**

```bash
k get nodes -o wide
k get pods -A
k cluster-info
```

---

## Lab 02 — kubeadm install on real VMs

**Goal:** Install Kubernetes on 2 Linux VMs using kubeadm.

**Steps:** Follow week 2 chapter sections 2–4 exactly, on both VMs:

1. Disable swap, load modules, sysctl.
2. Install containerd; switch cgroup to `systemd`.
3. Install kubelet, kubeadm, kubectl; `apt-mark hold`.
4. On the control plane: `sudo kubeadm init --pod-network-cidr=192.168.0.0/16`.
5. Install Calico.
6. On the worker: `sudo kubeadm join ...`.

**Verify:**

```bash
k get nodes
k -n kube-system get pods
```

All nodes Ready, CoreDNS Running.

---

## Lab 03 — Add another worker

**Goal:** Join a second worker node without re-initialising the cluster.

**Steps:**

```bash
# On the control plane
kubeadm token create --print-join-command
```

Run the printed command on the new worker (after the pre-flight steps from lab 2).

**Verify:** `k get nodes -o wide` shows the new node Ready.

---

## Lab 04 — Cluster upgrade

**Goal:** Upgrade a cluster from `v1.29.x` to `v1.30.x` with zero workload disruption.

**Steps:** Follow week 3 chapter sections 3–4 in order: control plane first, then each worker, with drain before and uncordon after.

**Verify:**

```bash
k get nodes -o wide       # all on the new version
k get pods -A             # nothing CrashLoopBackOff
```

---

## Lab 05 — Rotate cluster certs

**Goal:** Renew apiserver and other control plane certs.

**Steps:**

```bash
sudo kubeadm certs check-expiration
sudo kubeadm certs renew all

# Bounce the static pods so they pick up the new certs
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/
sleep 15
sudo mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/

# Regenerate admin kubeconfig if needed
sudo kubeadm kubeconfig user --client-name=admin --org=system:masters > ~/.kube/config
```

**Verify:** `sudo kubeadm certs check-expiration` shows fresh expiry dates.

---

## Lab 06 — etcd snapshot, delete, restore

**Goal:** Take a snapshot, delete a Deployment, restore the cluster.

**Steps:**

```bash
# 1. Create something we'll lose and restore
k create deployment doomed --image=nginx --replicas=3

# 2. Snapshot
sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/snap.db

# 3. Delete the deployment
k delete deployment doomed

# 4. Stop control plane
sudo mv /etc/kubernetes/manifests/etcd.yaml /tmp/
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/

# 5. Restore to new data dir
sudo ETCDCTL_API=3 etcdctl snapshot restore /opt/snap.db \
  --data-dir=/var/lib/etcd-restore

# 6. Point etcd.yaml at the new data dir (edit --data-dir and hostPath)
sudo vim /tmp/etcd.yaml

# 7. Restart control plane
sudo mv /tmp/etcd.yaml /etc/kubernetes/manifests/
sudo mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/
```

**Verify:** `k get deployment doomed` returns the deployment.

---

## Lab 07 — RBAC

**Goal:** Allow ServiceAccount `dev` in namespace `team-a` to list pods, nothing else.

**Steps:**

```bash
k create ns team-a
k -n team-a create serviceaccount dev
k -n team-a create role pod-reader --verb=get,list,watch --resource=pods
k -n team-a create rolebinding read-pods --role=pod-reader --serviceaccount=team-a:dev
```

**Verify:**

```bash
k auth can-i list pods --as=system:serviceaccount:team-a:dev -n team-a       # yes
k auth can-i list pods --as=system:serviceaccount:team-a:dev -n default      # no
k auth can-i delete pods --as=system:serviceaccount:team-a:dev -n team-a    # no
```

---

## Lab 08 — Static Pod

**Goal:** Create a pod that the kubelet runs from disk, not from the API.

**Steps:** On a worker node:

```bash
sudo tee /etc/kubernetes/manifests/static-web.yaml <<EOF
apiVersion: v1
kind: Pod
metadata: { name: static-web }
spec:
  containers:
    - name: web
      image: nginx:1.27
EOF
```

**Verify:** `k get pods -A | grep static-web` shows it as `static-web-<node-name>`.

---

## Lab 09 — Rollout & rollback

**Goal:** Deploy nginx, update the image, then roll back.

**Steps:**

```bash
k create deployment web --image=nginx:1.26 --replicas=3
k set image deployment/web nginx=nginx:1.27
k rollout status deployment/web
k rollout history deployment/web
k rollout undo deployment/web
```

**Verify:** `k get deploy web -o jsonpath='{.spec.template.spec.containers[0].image}'` is back to `nginx:1.26`.

---

## Lab 10 — ResourceQuota + LimitRange

**Goal:** Enforce sane defaults and a cap on namespace `team-a`.

**Steps:** Apply [`manifests/quota-limitrange.yaml`](../manifests/quota-limitrange.yaml).

**Verify:** Try to create a Pod that exceeds the quota:

```bash
k -n team-a run hog --image=nginx --requests='cpu=5,memory=20Gi'
```

You should get a rejection event.

---

## Lab 11 — Cordon, drain, nodeSelector

**Goal:** Move a workload to a specific node by labelling + draining.

**Steps:**

```bash
k label node worker-1 tier=frontend
k create deployment web --image=nginx --replicas=3
k patch deployment web -p '{"spec":{"template":{"spec":{"nodeSelector":{"tier":"frontend"}}}}}'
k cordon worker-2
k drain worker-2 --ignore-daemonsets --delete-emptydir-data
```

**Verify:** All `web` pods are on `worker-1`.

---

## Lab 12 — Taints & tolerations

**Goal:** Make a node accept only specific workloads.

**Steps:**

```bash
k taint node worker-1 dedicated=db:NoSchedule
k apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata: { name: db }
spec:
  tolerations:
    - { key: dedicated, operator: Equal, value: db, effect: NoSchedule }
  containers:
    - { name: db, image: postgres:16 }
EOF
```

**Verify:** Pod runs on worker-1. A vanilla Pod won't land there. Remove the taint with `k taint node worker-1 dedicated-`.

---

## Lab 13 — DaemonSet log collector

**Goal:** Run one fluent-bit pod per node.

**Steps:** Generate a Deployment YAML, change `kind: Deployment` → `kind: DaemonSet`, remove `replicas`. Apply.

**Verify:** `k get ds -A` shows one pod per node (matching pool size).

---

## Lab 14 — ConfigMap + Secret

**Goal:** Inject ENV vars from a ConfigMap and a Secret.

**Steps:**

```bash
k create configmap app-cfg --from-literal=ENV=prod --from-literal=LOG_LEVEL=info
k create secret generic db-creds --from-literal=user=admin --from-literal=pw='S3cret!'
k apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata: { name: cfgdemo }
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ['sleep','3600']
      envFrom:
        - configMapRef: { name: app-cfg }
        - secretRef:    { name: db-creds }
EOF
```

**Verify:** `k exec cfgdemo -- env | grep -E 'ENV|LOG_LEVEL|user|pw'`.

---

## Lab 15 — Sidecar container

**Goal:** Main container writes to a shared volume; sidecar tails it.

See [`manifests/sidecar-pod.yaml`](../manifests/sidecar-pod.yaml).

**Verify:** `k logs sidecar-demo -c sidecar` shows entries from the main container.

---

## Lab 16 — HPA

**Goal:** Autoscale a Deployment based on CPU.

**Steps:**

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
k create deployment web --image=hashicorp/http-echo --port=5678 -- -text=hi -listen=:5678
k set resources deploy/web --requests=cpu=100m
k autoscale deployment web --cpu-percent=50 --min=1 --max=5
```

Load it with `k run -it --rm load --image=busybox:1.36 --restart=Never -- /bin/sh -c "while true; do wget -qO- web:5678; done"`.

**Verify:** `k get hpa web` — replica count grows.

---

## Lab 17 — Service types

**Goal:** Expose the same Deployment three ways.

**Steps:**

```bash
k create deployment web --image=nginx
k expose deployment web --port=80 --name=web-clusterip
k expose deployment web --port=80 --type=NodePort --name=web-nodeport
k expose deployment web --port=80 --type=LoadBalancer --name=web-lb
k get svc
```

**Verify:**

```bash
k get svc web-nodeport -o jsonpath='{.spec.ports[0].nodePort}'
curl <node-ip>:<that-port>
```

---

## Lab 18 — DNS from a pod

**Goal:** Confirm cluster DNS resolves Services.

**Steps:**

```bash
k run -it --rm busybox --image=busybox:1.36 --restart=Never -- sh
# Inside:
nslookup web
nslookup web.default
nslookup web.default.svc.cluster.local
nslookup kubernetes.default
cat /etc/resolv.conf
```

**Verify:** All resolve. Note the search domains and `ndots:5`.

---

## Lab 19 — Ingress

**Goal:** Install ingress-nginx and route by path.

**Steps:**

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/baremetal/deploy.yaml

# Two backends
k create deployment web --image=hashicorp/http-echo -- -text="web" -listen=:5678
k expose deployment web --port=80 --target-port=5678
k create deployment api --image=hashicorp/http-echo -- -text="api" -listen=:5678
k expose deployment api --port=80 --target-port=5678

k create ingress demo --class=nginx \
  --rule="example.com/=web:80" \
  --rule="example.com/api=api:80"
```

**Verify:**

```bash
NODEPORT=$(k -n ingress-nginx get svc ingress-nginx-controller -o jsonpath='{.spec.ports[0].nodePort}')
curl -H "Host: example.com" http://<node-ip>:$NODEPORT/
curl -H "Host: example.com" http://<node-ip>:$NODEPORT/api
```

---

## Lab 20 — NetworkPolicy default-deny + allow

**Goal:** In namespace `team-a`, deny all traffic, then allow `web` → `api` only.

**Steps:** Apply [`manifests/netpol.yaml`](../manifests/netpol.yaml).

**Verify:** From a third pod in the same namespace, `wget -T 3 api` times out. From a pod labeled `app=web`, it succeeds.

---

## Lab 21 — StatefulSet with dynamic PVCs

**Goal:** A 3-replica StatefulSet, each with its own 1Gi volume.

**Steps:** Apply [`manifests/statefulset.yaml`](../manifests/statefulset.yaml).

**Verify:**

```bash
k get pvc           # data-web-0, data-web-1, data-web-2
k get pods          # web-0, web-1, web-2 in order
```

---

## Lab 22 — CrashLoopBackOff / ImagePullBackOff

**Goal:** Create two broken pods, fix them.

**Steps:**

```bash
# CrashLoopBackOff
k run badcmd --image=busybox:1.36 -- /nonexistent
k logs badcmd
k logs badcmd --previous   # may be empty if container never ran
k describe pod badcmd
k delete pod badcmd && k run badcmd --image=busybox:1.36 -- sleep 3600

# ImagePullBackOff
k run badimg --image=nginxx:1.27
k describe pod badimg
k delete pod badimg && k run badimg --image=nginx:1.27
```

---

## Lab 23 — Failing kubelet

**Goal:** Break kubelet (intentionally) and bring it back.

**Steps:** On a worker:

```bash
sudo systemctl stop kubelet
# From control plane:
k get nodes        # NotReady
sudo journalctl -u kubelet -n 30 --no-pager
sudo systemctl start kubelet
k get nodes -w
```

**Verify:** Node returns to Ready.

---

## Lab 24 — Broken service

**Goal:** Diagnose why a Service has no endpoints.

**Steps:** Create a Service with a deliberate selector typo (e.g. `app=Web` while pods have `app=web`). Then walk the troubleshooting tree:

```bash
k get svc demo -o yaml
k describe svc demo            # Endpoints: <none>
k get endpointslices -l kubernetes.io/service-name=demo
k get pods --show-labels
# Fix the selector
k patch svc demo -p '{"spec":{"selector":{"app":"web"}}}'
k describe svc demo            # endpoints appear
```

---

## Lab 25 — jsonpath + custom-columns drills

**Goal:** Build muscle memory for surgical kubectl output.

**Drills:**

```bash
k get pods -A -o jsonpath='{range .items[*]}{.metadata.namespace}{"/"}{.metadata.name}{"\t"}{.spec.nodeName}{"\n"}{end}'

k get nodes -o custom-columns='NAME:.metadata.name,IP:.status.addresses[?(@.type=="InternalIP")].address,VERSION:.status.nodeInfo.kubeletVersion'

k get pods -o custom-columns='POD:.metadata.name,IMAGE:.spec.containers[*].image' --sort-by=.spec.nodeName

k get events -A --sort-by=.lastTimestamp -o custom-columns='TIME:.lastTimestamp,NS:.involvedObject.namespace,KIND:.involvedObject.kind,NAME:.involvedObject.name,REASON:.reason,MSG:.message'
```

---

## Lab 26 — Full mock run

**Goal:** Sit a 2-hour timed run.

**Where:** Killer.sh (comes with your exam voucher) or killercoda.com scenarios.

**Rules:**

- Phone in another room.
- No notes besides what you'd be allowed at the real exam (k8s docs).
- One sheet of scratch paper.

**Debrief:** For every task you got wrong or slow, write it down. That's your study list for the next 48 hours.
