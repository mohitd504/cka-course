# kubectl cheat sheet

The commands you will type most often during the exam.

## Setup (paste at the start of every session)

```bash
alias k=kubectl
export do='--dry-run=client -o yaml'
export now='--force --grace-period=0'
source <(kubectl completion bash)
complete -F __start_kubectl k
```

## Context & namespace

```bash
k config get-contexts
k config use-context <name>
k config set-context --current --namespace=<ns>
k config view --minify
```

## Get / describe

```bash
k get pods                              # current namespace
k get pods -A                            # all namespaces
k get pods -o wide                       # extra columns
k get pods -l app=web                    # by label
k get pods --field-selector spec.nodeName=node-1
k get pods --watch                       # follow
k get all                                # most common kinds
k describe <kind> <name>                 # events at the bottom
k explain <kind>[.<field>] --recursive   # full schema, no internet
```

## Generate YAML imperatively

```bash
k run nginx --image=nginx:1.27 $do > pod.yaml
k create deployment web --image=nginx --replicas=3 $do > d.yaml
k create job hello --image=busybox -- echo hi $do > j.yaml
k create cronjob nightly --image=busybox --schedule='*/5 * * * *' -- date $do > c.yaml
k create configmap cfg --from-literal=ENV=prod $do > cm.yaml
k create secret generic creds --from-literal=pw=foo $do > s.yaml
k create role pr --verb=get,list --resource=pods $do > r.yaml
k create rolebinding rb --role=pr --serviceaccount=ns:sa $do > rb.yaml
k create serviceaccount ci $do > sa.yaml
k expose deployment web --port=80 --target-port=8080 $do > svc.yaml
k create ingress demo --class=nginx --rule='ex.com/=web:80' $do > ing.yaml
```

## Apply, edit, patch, delete

```bash
k apply -f file.yaml
k edit <kind> <name>
k patch <kind> <name> -p '{"spec":{"replicas":5}}'
k label pod nginx tier=frontend
k annotate pod nginx owner=ops
k delete pod nginx
k delete pod nginx $now                  # force delete
k delete -f file.yaml
```

## Rollout (Deployment)

```bash
k rollout status   deployment/web
k rollout history  deployment/web
k rollout undo     deployment/web
k rollout undo     deployment/web --to-revision=3
k rollout pause    deployment/web
k rollout resume   deployment/web
k set image deployment/web web=nginx:1.28
k scale deployment/web --replicas=10
```

## Exec / logs / cp

```bash
k logs <pod>
k logs <pod> -c <container>
k logs <pod> --previous
k logs -l app=web --tail=50
k logs deploy/web -f
k exec -it <pod> -- sh
k cp <pod>:/path/to/file ./local
```

## Auth check

```bash
k auth can-i list pods
k auth can-i get secrets -n team-a --as=system:serviceaccount:team-a:dev
```

## Node maintenance

```bash
k cordon <node>
k drain  <node> --ignore-daemonsets --delete-emptydir-data
k uncordon <node>
k taint node <node> dedicated=db:NoSchedule
k taint node <node> dedicated-                       # remove
k label node <node> tier=frontend
```

## jsonpath quick wins

```bash
# Pod names
k get pods -o jsonpath='{.items[*].metadata.name}'

# Pod name + node
k get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.nodeName}{"\n"}{end}'

# Node InternalIPs
k get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalIP")].address}'

# First container image of each pod
k get pods -o jsonpath='{.items[*].spec.containers[0].image}'
```

## custom-columns (often easier than jsonpath)

```bash
k get pods -o custom-columns='NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName'

k get nodes -o custom-columns='NAME:.metadata.name,VERSION:.status.nodeInfo.kubeletVersion'

k get pods --sort-by=.spec.nodeName
k get events -A --sort-by=.lastTimestamp
```

## Top (needs metrics-server)

```bash
k top nodes
k top pods
k top pods -A --containers
```
