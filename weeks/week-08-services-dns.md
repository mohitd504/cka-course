# Week 8 — Services & Cluster DNS

**Goal:** Understand how traffic gets from outside the cluster (and between pods) to the right container. Master the four Service types and CoreDNS.

**Est. time:** 7 hours.

---

## 1. The problem Services solve

Pods are mortal. Their IPs change. You can't hard-code a Pod IP in another Pod's config.

A **Service** is a stable virtual IP + DNS name that load-balances to a set of Pods selected by labels.

```yaml
apiVersion: v1
kind: Service
metadata: { name: web }
spec:
  selector: { app: web }
  ports:
    - port: 80
      targetPort: 8080
```

| Field | Meaning |
| --- | --- |
| `port` | The port the Service exposes |
| `targetPort` | The port on the backing Pod |
| `nodePort` | (NodePort only) the port opened on every node |

## 2. Service types

### ClusterIP (default)

In-cluster only. The Service gets a virtual IP from the service CIDR (`10.96.0.0/12` by default).

```bash
k expose deployment web --port=80 --target-port=8080
```

### NodePort

Same as ClusterIP **plus** every node opens a port (default range 30000–32767) that forwards into the Service.

```bash
k expose deployment web --type=NodePort --port=80 --target-port=8080
```

Reach it via `http://<any-node-IP>:<nodePort>`.

### LoadBalancer

Same as NodePort **plus** a cloud LB out front. On bare metal you'd use something like MetalLB to fulfill it.

### ExternalName

A DNS alias — no proxying. Maps the Service name to a CNAME.

```yaml
spec:
  type: ExternalName
  externalName: db.example.com
```

### Headless service (`clusterIP: None`)

No virtual IP. DNS returns the Pod IPs directly. Required for StatefulSets so each pod is individually addressable as `pod-N.service.namespace.svc.cluster.local`.

## 3. Endpoints and EndpointSlices

A Service is just a label selector. The **EndpointSlice controller** continuously updates the list of backing Pod IPs as pods come and go.

```bash
k get endpointslices
k get endpointslices -l kubernetes.io/service-name=web
k describe svc web    # shows the endpoints inline
```

If `Endpoints:` is `<none>`, your selector matches no pods (or all pods are NotReady). That's the first place to look when a Service "doesn't work".

## 4. kube-proxy

kube-proxy runs as a DaemonSet on every node. It programs the node's networking so traffic to `ClusterIP:port` lands on a backing Pod.

Three modes:

| Mode | How it works |
| --- | --- |
| `iptables` (default) | Random rule selection per connection |
| `ipvs` | Kernel-level virtual server, better at huge scale, more selection algorithms |
| `nftables` | Newer, replacing iptables long-term |

Check it:

```bash
k -n kube-system get pods -l k8s-app=kube-proxy
k -n kube-system logs ds/kube-proxy
sudo iptables -t nat -L KUBE-SERVICES -n | head
```

## 5. CoreDNS

CoreDNS runs in `kube-system` and answers DNS for cluster names.

```bash
k -n kube-system get pods -l k8s-app=kube-dns
k -n kube-system get cm coredns -o yaml
```

### DNS naming convention

- A Service named `web` in namespace `team-a`: `web.team-a.svc.cluster.local`
- Short forms work within the same namespace: `web` or `web.team-a`
- A pod's IP `10.244.1.5` becomes `10-244-1-5.team-a.pod.cluster.local`

Test from a Pod:

```bash
k run -it --rm busybox --image=busybox:1.36 --restart=Never -- nslookup web.team-a
k run -it --rm busybox --image=busybox:1.36 --restart=Never -- nslookup kubernetes.default
```

The `kubernetes.default` Service should always resolve — it's how pods talk to the apiserver.

### Pod's /etc/resolv.conf

```
nameserver 10.96.0.10           # the CoreDNS Service IP
search team-a.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

`ndots:5` means anything with fewer than 5 dots is tried against each entry in `search` first. That's why `web` resolves to `web.team-a.svc.cluster.local`.

## 6. Troubleshooting service connectivity

When "I can't reach the Service" comes up — work the chain:

1. **Does the Service exist and have endpoints?** `k describe svc <name>`. If endpoints are empty, fix the selector or fix the pods (probably NotReady).
2. **Do the target pods accept on `targetPort`?** `k exec <pod> -- curl localhost:<targetPort>`.
3. **DNS works?** From a busybox pod, `nslookup <service>`.
4. **kube-proxy healthy?** `k -n kube-system get ds kube-proxy`.
5. **NetworkPolicy blocking?** (Covered in week 9.)
6. **For NodePort/LB:** correct port, firewall open, node reachable.

## 7. Common pitfalls

- **`targetPort` wrong.** Service forwards traffic into a port the container isn't listening on.
- **Selector typo.** `app=web` on the Service, `app=Web` on the Pod template. Case matters.
- **Pods not Ready** because of failing readiness probes → excluded from endpoints automatically.
- **NodePort outside the configured range.** Default 30000–32767. Pick within that range.
- **Cross-namespace lookups by short name fail.** Use the FQDN `name.namespace.svc.cluster.local`.

## 8. Check yourself

1. Name the four Service types and one use case each.
2. Where do you look when a Service has no endpoints?
3. What does `ndots:5` do in `/etc/resolv.conf`?
4. How do you check what kube-proxy is doing on a node?
5. Resolve the apiserver Service from inside a Pod — what's its DNS name?

## 9. Labs

- [Lab 17](../labs/README.md) — expose Deployment as ClusterIP/NodePort/LoadBalancer.
- [Lab 18](../labs/README.md) — DNS lookup from a Pod.
