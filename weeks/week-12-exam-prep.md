# Week 12 — Mock Exams & Exam Day Prep

**Goal:** Convert knowledge into speed. Build muscle memory for the kubectl shortcuts, finish two Killer.sh simulators, and arrive on exam day calm.

**Est. time:** 8 hours.

---

## 1. The week's structure

| Day | Activity |
| --- | --- |
| 1 | Killer.sh simulator session #1 — full 2 hours, no pauses |
| 2 | Review every question; redo any you missed from scratch |
| 3 | Targeted drills on weak topics (`kubectl` jsonpath, etcd restore, RBAC) |
| 4 | Killer.sh simulator session #2 |
| 5 | Final review; build a one-page personal cheat sheet |
| 6 | Light review — no new material, just docs navigation drills |
| 7 | Exam day, or rest before exam day |

The simulator is **harder than the real exam**. People who score 70% on Killer.sh routinely pass the real CKA with room to spare.

## 2. Imperative cheats you must have memorized

```bash
alias k=kubectl
export do='--dry-run=client -o yaml'
export now='--force --grace-period=0'

# Generate YAML
k run nginx --image=nginx $do > pod.yaml
k create deployment web --image=nginx --replicas=3 $do > deploy.yaml
k create job hello --image=busybox -- echo hi $do > job.yaml
k create cronjob nightly --image=busybox --schedule='*/5 * * * *' -- date $do > cron.yaml
k create configmap cfg --from-literal=ENV=prod $do > cm.yaml
k create secret generic creds --from-literal=pw=foo $do > sec.yaml
k create role pod-reader --verb=get,list --resource=pods $do > role.yaml
k create rolebinding rb --role=pod-reader --serviceaccount=ns:sa $do > rb.yaml
k expose deployment web --port=80 --target-port=8080 $do > svc.yaml
k create ingress web --class=nginx --rule='example.com/=web:80' $do > ing.yaml

# Fast deletes
k delete pod nginx $now
```

## 3. Docs navigation drill

You can use only `kubernetes.io/docs`. Time yourself: from the home page, can you reach the **right** doc page in under 30 seconds for each of these?

- A NetworkPolicy example
- The kubectl cheat sheet
- A StatefulSet manifest example
- The `kubeadm upgrade` walk-through
- An RBAC role example
- An Ingress manifest example
- An HPA manifest example
- The etcd backup task page

Bookmark the cheat sheet and the "Tasks" section of the docs. In the exam UI you get one folder of bookmarks — use it.

## 4. Time management on exam day

You'll have ~15–20 questions in 2 hours. That's roughly **6 minutes per task on average**, but tasks are weighted (you can see the weight per question).

Suggested rhythm:

1. **First 5 minutes:** scan all questions. Flag the easy/high-weight ones to do first.
2. **Easy first.** Bank points. Build momentum.
3. **Skip ruthlessly.** If a task is dragging past 10 minutes, mark it for review and move on.
4. **Last 15 minutes:** revisit flagged tasks.

Always switch context as the very first command of every task:

```bash
kubectl config use-context <name>
```

## 5. Exam logistics — the boring critical stuff

- **ID.** Government-issued photo ID matching your registration name exactly.
- **Environment.** Quiet room, clean desk, no second monitor, no books, no notes, no phone.
- **Webcam scan.** Room scan before start — corners, ceiling, under desk, ears (no earphones).
- **Browser.** PSI browser; close everything else.
- **Connection.** Wired ethernet if possible; have a phone hotspot as a backup.
- **Power.** Plug your laptop in. Disable sleep.
- **No bathroom breaks.** 2 hours straight. Go beforehand.
- **Allowed:** clear glass of water, one sheet of "blank scratch paper" (depends on proctor) or the in-browser notepad.

## 6. Mental approach

- Read the **full question** before typing. Half the time, the second sentence changes everything.
- Note the **target namespace** — it's usually given. Pin it with `kubectl config set-context --current --namespace=<ns>` so you stop typing `-n` every time.
- Save your YAML to clearly named files (`q3.yaml`) in case you need to come back.
- After every change, **verify**: `k get`, `k describe`, `k logs`, or whatever the question actually asks you to prove.
- Don't panic on a broken cluster — that's literally a task type.

## 7. The personal one-pager

By the end of this week build *your own* one-page cheat sheet of:

- the imperative commands you use most;
- the 3–4 jsonpath snippets you keep forgetting;
- the etcd snapshot command in full;
- the kubeadm upgrade order;
- the troubleshooting decision tree.

Hand-write it. Re-write it. By exam day you won't need it — but it's the act of writing that locks it in.

## 8. Check yourself — the final 10

If you can answer all of these in <30 seconds each, you're ready.

1. Write the etcd snapshot save command in full from memory.
2. Generate a Pod manifest with a specific image and resource limits in one line.
3. Roll back a Deployment to revision 3.
4. Create an Ingress with one host and one path.
5. Create an RBAC role that allows `get,list,watch` on pods in a single namespace, and bind it to a ServiceAccount.
6. Drain a node, including the right flags for DaemonSets and emptyDir.
7. Show all pods sorted by node, with one command.
8. Create a NetworkPolicy that denies all ingress in a namespace.
9. Restart kubelet on a node — full command sequence.
10. Restore etcd from a snapshot — list the four steps.

## 9. Final labs

- [Lab 26](../labs/README.md) — full Killer.sh-style mock run, timed.

## 10. Booking the exam

- Verify your laptop with the PSI compatibility check **the day before** the exam.
- Run the room scan in advance to spot issues.
- If your network is shaky, reschedule rather than fight it. Most candidates get one free reschedule.

Good luck. You've put the reps in. Trust the process.
