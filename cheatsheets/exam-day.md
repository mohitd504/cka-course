# Exam day cheat sheet

Print this. Read it the morning of.

## Setup (first 60 seconds of every session)

```bash
alias k=kubectl
export do='--dry-run=client -o yaml'
export now='--force --grace-period=0'
source <(kubectl completion bash)
complete -F __start_kubectl k
```

## First command of every task

```bash
kubectl config use-context <name>            # given in the question
kubectl config set-context --current --namespace=<ns>   # if a ns is named
```

Forgetting the context is the single most common way candidates lose points.

## Order of operations

1. Scan all questions in the first 5 minutes; mentally rank by weight × difficulty.
2. Easy / high-weight first.
3. Skip ruthlessly past 10 minutes on any single task.
4. Save 15 minutes at the end for flagged tasks.

## Time budget

| Task weight | Spend up to |
| --- | --- |
| 2% | 3 min |
| 4-5% | 6 min |
| 7-10% | 10-12 min |
| 12%+ | 15 min, then flag and move on if stuck |

## When something's broken

1. Switch context. Confirm namespace.
2. `k get nodes` — all Ready?
3. `k get pods -A | grep -vE 'Running|Completed'` — anything broken?
4. `k get events -A --sort-by=.lastTimestamp | tail -30`
5. `k describe <kind> <name>` — read the Events section.
6. `k logs <pod> [--previous]`

For static pods (apiserver/etcd/scheduler/cm): edit `/etc/kubernetes/manifests/*.yaml`. Move the file out + back to force a restart.

For kubelet: `sudo systemctl status kubelet && sudo journalctl -u kubelet -n 50`.

## The high-value one-liners

```bash
# Generate manifests
k run <name> --image=<img> $do > p.yaml
k create deployment <n> --image=<img> --replicas=3 $do > d.yaml
k expose deploy <n> --port=80 --target-port=8080 $do > s.yaml
k create ingress <n> --class=nginx --rule='host/path=svc:80' $do > i.yaml
k create configmap <n> --from-literal=K=V $do
k create secret generic <n> --from-literal=K=V $do
k create role <n> --verb=v --resource=r $do
k create rolebinding <n> --role=<r> --serviceaccount=<ns>:<sa> $do

# Pull a manifest from a running object
k get <kind> <name> -o yaml > snapshot.yaml

# Force-delete a stuck pod
k delete pod <n> $now

# Switch namespace
k config set-context --current --namespace=<ns>

# Drain / uncordon
k drain <node> --ignore-daemonsets --delete-emptydir-data
k uncordon <node>

# Pod-to-service quick test
k run -it --rm busybox --image=busybox:1.36 --restart=Never -- wget -qO- <svc>:80
```

## Don't forget

- `--record` is deprecated; if asked for "change cause" use `k annotate deploy/web kubernetes.io/change-cause='reason'`.
- StatefulSet needs a headless service.
- HPA needs container CPU requests.
- NetworkPolicy default-deny breaks DNS — allow egress to kube-dns.
- After editing certs, restart static pods.
- After kubeadm upgrade apply, you still need to upgrade the kubelet manually.
- `apt-mark hold kubelet kubeadm kubectl` always.

## Mindset

- Read the **whole** question first.
- Verify with `k get` / `k describe` after every change.
- One broken task is fine. Two broken tasks is fine. Just keep moving.
- You can lose 34% and still pass.
