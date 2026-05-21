# Sample manifests

Ready-to-apply YAML you can lift into your labs. Apply with `kubectl apply -f <file>`.

| File | What it is |
| --- | --- |
| `deployment.yaml` | 3-replica nginx Deployment + ClusterIP Service with probes and resources. |
| `statefulset.yaml` | StatefulSet + headless Service + `volumeClaimTemplates`. |
| `quota-limitrange.yaml` | Namespace + LimitRange + ResourceQuota. |
| `sidecar-pod.yaml` | Multi-container Pod: producer + log-tailing sidecar. |
| `netpol.yaml` | Default-deny ingress, allow web→api, allow DNS egress. |
| `rbac.yaml` | ServiceAccount + Role + RoleBinding (pod-reader scope). |
| `ingress.yaml` | Two-path Ingress for `example.com`. |
| `hpa.yaml` | HPA scaling a Deployment by CPU utilisation. |
| `cronjob.yaml` | CronJob with concurrency, retries, and history limits. |
