# Week 11 — Troubleshooting (30% of the exam)

**Goal:** Diagnose and fix broken pods, broken nodes, broken control planes, broken networking. Build a mental decision tree so you never freeze.

**Est. time:** 9 hours.

---

## 1. The general approach

When something's broken on the exam, fight the urge to start typing. Spend 60 seconds asking:

1. **What context am I in?** `kubectl config current-context`
2. **What namespace?** `kubectl config view --minify`
3. **What is the failure mode?** Pod state, node state, service state?
4. **Where would the error surface?** kubectl events, container logs, kubelet logs, journalctl?

Then start probing — narrow to wide.

```bash
k get pods -A | grep -vE 'Running|Completed'    # the broken stuff first
k get nodes
k get events -A --sort-by=.lastTimestamp | tail
```

## 2. Application failures

### Pod stuck in `Pending`

The scheduler couldn't place it.

```bash
k describe pod <name>
```

Look at `Events`:

- "0/3 nodes available: insufficient cpu" → not enough room. Lower requests or add a node.
- "didn't match Pod's node affinity/selector" → fix the selector or label a node.
- "had untolerated taint" → add a toleration or remove the taint.
- "no volume plugin matched" → wrong StorageClass or no provisioner.

### `ImagePullBackOff` / `ErrImagePull`

```bash
k describe pod <name>     # check the exact image string + error
```

- Image name typo? `nginx:1.27` vs `nginxx:1.27`.
- Private registry without an `imagePullSecret`?
- Wrong tag?
- Network from the node to the registry blocked?

### `CrashLoopBackOff`

The container keeps starting and dying.

```bash
k logs <pod>                  # current container
k logs <pod> --previous       # last-attempt logs, often the useful ones
k describe pod <pod>          # check last state, exit code, reason
```

Common causes:

| Reason in `describe` | What it means |
| --- | --- |
| `OOMKilled` | Memory limit too low |
| `Error` with exit code 1 | App bug — read logs |
| `Completed` then restart loop | Wrong `restartPolicy` for a one-shot Job-like workload |

### `Init:0/N`

An init container hasn't finished. Look at it:

```bash
k logs <pod> -c <init-container-name>
```

### `Pending` with no events

The Pod hasn't been picked up by the scheduler at all → scheduler may be down (`k -n kube-system get pods | grep scheduler`).

## 3. Control plane failures

### apiserver down

You can't run `kubectl`. The apiserver is a static pod — check the file system directly on the control plane:

```bash
sudo ls /etc/kubernetes/manifests/
sudo cat /etc/kubernetes/manifests/kube-apiserver.yaml

# Container engine view
sudo crictl ps -a | grep apiserver
sudo crictl logs <container-id>
```

Common: someone edited the manifest and broke the YAML. The kubelet keeps trying to start it.

To restart the pod: edit (and fix) the manifest, or move it out of the directory and back in:

```bash
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/
# kubelet stops it
sleep 10
sudo mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/
# kubelet restarts it
```

### scheduler / controller-manager down

```bash
k -n kube-system get pods
k -n kube-system logs <pod-name>
```

Same fix pattern — they're static pods too, in `/etc/kubernetes/manifests/`.

### etcd down

```bash
sudo crictl ps -a | grep etcd
sudo crictl logs <etcd-container>
```

If etcd is corrupt, restore from snapshot (see week 4).

## 4. Worker node failures

A node shows `NotReady`.

```bash
k describe node <name>
```

Read the `Conditions` block — `Ready: False` will name the reason: `KubeletNotReady`, `KubeletStopped`, `OutOfDisk`, etc.

On the node itself:

```bash
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 100 --no-pager
sudo systemctl status containerd
sudo journalctl -u containerd -n 50 --no-pager
```

Common kubelet failures:

| Log line | Fix |
| --- | --- |
| `failed to load Kubelet config: ... no such file` | Restore `/var/lib/kubelet/config.yaml`. |
| `unable to authenticate to the apiserver` | Bad `/etc/kubernetes/kubelet.conf` (cert expired or wrong cluster). |
| `cgroup driver mismatch` | Align kubelet + containerd to `systemd`. |
| `failed pull image ... no space left on device` | Node disk full — clean images: `sudo crictl rmi --prune`. |

After fixing:

```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

Then watch from the control plane: `k get nodes -w`.

## 5. Service / networking failures

The decision tree from week 8, expanded:

```
Can the pod reach itself on the target port?
  -> No: container isn't listening. Fix the app or readinessProbe.
  -> Yes:
     Does `k get endpointslices -l kubernetes.io/service-name=<svc>` show pods?
       -> No: selector mismatch or pods NotReady.
       -> Yes:
          From another pod, can you `wget -qO- <serviceName>:<port>`?
            -> No: DNS or NetworkPolicy.
               - `nslookup <serviceName>` works?
                  - No: CoreDNS down (k -n kube-system get pods | grep coredns).
                  - Yes: NetworkPolicy is blocking. List them with k get netpol -A.
            -> Yes: success — Service works inside cluster.
              Externally still broken?
                 - NodePort: firewall, correct port?
                 - LoadBalancer: cloud LB created?
                 - Ingress: ingressClassName, controller running?
```

## 6. Logging and observability

```bash
k logs <pod>                       # stdout/stderr of main container
k logs <pod> -c <name>             # specific container
k logs <pod> --previous            # last terminated container
k logs -l app=web --tail=50        # by label
k logs deploy/web --tail=100 -f    # deployment-level (random pod)

k get events -A --sort-by=.lastTimestamp | tail -n 30
k top nodes
k top pods -A
```

`k top` requires metrics-server.

## 7. The jsonpath drill

Used to surgically extract fields under exam time pressure.

```bash
# All pod names
k get pods -o jsonpath='{.items[*].metadata.name}'

# Pod name + node, one per line
k get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.nodeName}{"\n"}{end}'

# Image of the first container in each pod
k get pods -o jsonpath='{.items[*].spec.containers[0].image}'

# Nodes' internal IPs
k get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalAddress")].address}'
```

Often easier alternative — custom columns:

```bash
k get pods -o custom-columns='NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName'
```

## 8. Common pitfalls

- **Forgot to switch context.** You "fixed" the wrong cluster.
- **Edited a static pod manifest with broken YAML** → the kubelet keeps crashlooping it.
- **Drained a node and walked away** → forgot to `uncordon` it. The node looks healthy but no workloads land.
- **NetworkPolicy default-deny applied without egress to DNS** → everything looks broken.
- **`previous` logs missing** because the container was never restarted; the *current* container is the problem.

## 9. Check yourself

Walk through, out loud:

1. "A Pod is `ImagePullBackOff`. What do I check, in order?"
2. "A node is `NotReady`. Three log sources, in order?"
3. "I can't curl the Service from another pod. What's the decision tree?"
4. "The apiserver is down. What's a fast safe way to restart it?"
5. "Give me a `jsonpath` that prints `<podName> <nodeName>` for every pod."

If you stumble on any of these, drill the chapter again. This is 30% of the exam.

## 10. Labs

- [Lab 22](../labs/README.md) — fix CrashLoopBackOff + ImagePullBackOff.
- [Lab 23](../labs/README.md) — diagnose and fix a failing kubelet.
- [Lab 24](../labs/README.md) — trace a broken service end-to-end.
- [Lab 25](../labs/README.md) — jsonpath + custom-columns drills.
