# CKA Course — Certified Kubernetes Administrator

A self-paced, 12-week course for the **Certified Kubernetes Administrator (CKA)** exam, aligned to the [CNCF curriculum](https://github.com/cncf/curriculum).

> Built for someone who already knows Docker and has touched Kubernetes a little. By the end of this course you will be able to install, operate, secure, and troubleshoot a production-style Kubernetes cluster — and pass the CKA exam.

---

## Why this course exists

The CKA exam is **100% hands-on**. You get a real cluster, a terminal, and 2 hours to complete ~15–20 tasks against the `kubernetes.io/docs` site as your only reference. The exam doesn't care if you can recite YAML — it cares whether you can fix a broken kubelet at 11pm.

This course is structured around that reality. Each week pairs **conceptual depth** with **muscle-memory practice** so the commands and YAML come out of your fingers without thinking.

## Exam at a glance

| Item | Detail |
| --- | --- |
| Duration | 2 hours |
| Format | Performance-based (real cluster, real terminal) |
| Passing score | 66% |
| Cost | ~$395 (often discounted; voucher includes 1 retake + Killer.sh simulator) |
| Allowed during exam | Only `kubernetes.io/docs`, `kubernetes.io/blog`, and one bookmark to the GitHub docs repo |
| Validity | 2 years |

### Domain weighting

| Domain | Weight |
| --- | --- |
| Cluster Architecture, Installation & Configuration | 25% |
| Workloads & Scheduling | 15% |
| Services & Networking | 20% |
| Storage | 10% |
| Troubleshooting | **30%** |

Troubleshooting is the single biggest domain. Treat it as such.

---

## Course roadmap

| Week | Title | Domain focus |
| --- | --- | --- |
| [01](weeks/week-01-fundamentals.md) | Kubernetes fundamentals refresher | Architecture |
| [02](weeks/week-02-cluster-install.md) | Cluster install with kubeadm | Cluster setup |
| [03](weeks/week-03-upgrades.md) | Cluster lifecycle & upgrades | Cluster setup |
| [04](weeks/week-04-etcd-ha.md) | etcd backup, restore & HA | Cluster setup |
| [05](weeks/week-05-workloads.md) | Pods, Deployments, StatefulSets | Workloads |
| [06](weeks/week-06-scheduling.md) | Scheduling & resource management | Workloads |
| [07](weeks/week-07-config-scaling.md) | Config, secrets, scaling | Workloads |
| [08](weeks/week-08-services-dns.md) | Services & cluster DNS | Networking |
| [09](weeks/week-09-ingress-netpol.md) | Ingress, NetworkPolicy, CNI | Networking |
| [10](weeks/week-10-storage.md) | Storage | Storage |
| [11](weeks/week-11-troubleshooting.md) | Troubleshooting | Troubleshooting |
| [12](weeks/week-12-exam-prep.md) | Mock exams & exam day prep | All |

## Hands-on labs

All 26 lab walkthroughs live in [`labs/`](labs/README.md). They map back to the week numbers, so you can drill the lab the same day you read the chapter.

## Cheat sheets

When you're under time pressure, reach for these:

- [`cheatsheets/kubectl.md`](cheatsheets/kubectl.md) — imperative shortcuts, jsonpath, custom-columns
- [`cheatsheets/kubeadm.md`](cheatsheets/kubeadm.md) — install, join, upgrade, reset
- [`cheatsheets/etcdctl.md`](cheatsheets/etcdctl.md) — snapshot save/restore, env vars
- [`cheatsheets/exam-day.md`](cheatsheets/exam-day.md) — the final pre-exam checklist

## Sample manifests

YAML you can lift, edit, and apply directly — see [`manifests/`](manifests/).

---

## How to study

1. **Read the week's chapter end-to-end** without typing anything. Take notes.
2. **Open a cluster** (kind, minikube, or two cheap VMs) and **redo every command** in the chapter from memory.
3. **Run the labs for that week** in `labs/`. Don't copy-paste — type it.
4. **Self-test** with the "Check yourself" questions at the bottom of each chapter.
5. **Update your tracker** (the `.xlsx` file at the repo root, if you have it). Mark the week Done only when you can rebuild the lab from scratch.

### Tools you'll need

- A Linux machine or two (Ubuntu 22.04 LTS is the easiest target). Two small VMs (2 CPU, 2 GB) are enough for kubeadm practice.
- For local-only practice: [`kind`](https://kind.sigs.k8s.io/) or [`minikube`](https://minikube.sigs.k8s.io/).
- `kubectl` matching your cluster version.
- A browser bookmarked to [`kubernetes.io/docs`](https://kubernetes.io/docs/).

### Aliases that save your life on exam day

Put these in your shell **the moment you log in** for both practice and the real exam:

```bash
alias k=kubectl
export do='--dry-run=client -o yaml'
export now='--force --grace-period=0'
source <(kubectl completion bash)
complete -F __start_kubectl k
```

`k run nginx --image=nginx $do > pod.yaml` then opens in vim and you edit. That single workflow generates most of the manifests you'll need.

---

## Contributing / using this repo

Fork it, clone it, push your own notes per week into the `weeks/` files, and treat your fork as your study journal. The repo is plain markdown so it renders nicely on GitHub.

## License

This course is provided as-is for personal study. Trademarks belong to their respective owners (Kubernetes, CNCF, etc.).
