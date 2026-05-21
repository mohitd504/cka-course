# Week 9 — Ingress, NetworkPolicy, CNI

**Goal:** Route external HTTP traffic with Ingress. Lock down pod-to-pod traffic with NetworkPolicies. Understand what the CNI is doing under the hood.

**Est. time:** 8 hours.

---

## 1. Why Ingress?

A `LoadBalancer` Service per app gets expensive fast (one cloud LB per Service). **Ingress** lets you put one HTTP(S) reverse proxy in front of many Services, routing by host and path.

You need two things:

1. An **Ingress controller** (nginx, Traefik, HAProxy, cloud-specific). Kubernetes does **not** ship one by default — you install it.
2. **Ingress resources** that declare the routing rules.

## 2. Install ingress-nginx

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/baremetal/deploy.yaml

# Wait for it
kubectl -n ingress-nginx get pods -w
```

For bare metal you'll typically expose the controller as `NodePort` or pair it with MetalLB.

## 3. Ingress resource

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service: { name: api,  port: { number: 80 } }
          - path: /
            pathType: Prefix
            backend:
              service: { name: web,  port: { number: 80 } }
  tls:
    - hosts: [app.example.com]
      secretName: app-tls
```

Key fields:

| Field | What it does |
| --- | --- |
| `ingressClassName` | Which controller picks this up — must match an installed `IngressClass`. |
| `pathType` | `Prefix`, `Exact`, or `ImplementationSpecific`. |
| `tls.secretName` | A `kubernetes.io/tls` Secret with `tls.crt` + `tls.key`. |

Generate imperatively:

```bash
k create ingress web --class=nginx \
  --rule="app.example.com/=web:80" \
  --rule="app.example.com/api=api:80"
```

## 4. NetworkPolicy

By default, **all pods can talk to all pods**. A NetworkPolicy switches a namespace to deny-by-default for the pods it selects, then explicitly re-allows traffic.

NetworkPolicies only work if your CNI implements them (Calico, Cilium, Weave). Flannel by itself does not.

### Default-deny everything in a namespace

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny, namespace: team-a }
spec:
  podSelector: {}            # selects all pods in the namespace
  policyTypes: [Ingress, Egress]
```

No `ingress:` or `egress:` blocks = nothing allowed.

### Allow specific traffic

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-web-to-api, namespace: team-a }
spec:
  podSelector:
    matchLabels: { app: api }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: web }
      ports:
        - protocol: TCP
          port: 8080
```

Mental model: each NetworkPolicy adds **allow** rules to pods that match `podSelector`. The union of all matching policies is the allowed set. The pods are flipped to deny-by-default the moment any policy selects them.

### Egress example — allow DNS only

```yaml
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: kube-system }
          podSelector:
            matchLabels: { k8s-app: kube-dns }
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
```

### Common policy patterns

| Pattern | Recipe |
| --- | --- |
| Deny all ingress for a namespace | `podSelector: {}`, `policyTypes: [Ingress]` |
| Allow ingress only from same namespace | `from: - podSelector: {}` |
| Allow ingress from a specific namespace | `from: - namespaceSelector: { matchLabels: { ... } }` |
| Allow specific external CIDRs | `from: - ipBlock: { cidr: 10.0.0.0/24, except: [10.0.0.5/32] }` |

## 5. CNI in 5 minutes

The Container Network Interface (CNI) is the plugin spec that gives Pods network connectivity. The kubelet calls the CNI plugin on the node when it sets up a Pod's network namespace.

Popular plugins:

| Plugin | Strengths |
| --- | --- |
| **Calico** | NetworkPolicies, BGP routing, very popular for kubeadm |
| **Cilium** | eBPF-based, advanced policies, observability |
| **Flannel** | Dead simple overlay; no NetworkPolicy support on its own |
| **Weave** | Easy mesh networking |

Inspect the CNI on a node:

```bash
ls /etc/cni/net.d/
cat /etc/cni/net.d/10-calico.conflist
```

Routing/dataplane verifications:

```bash
sudo crictl pods             # what pods does this node know about
ip route                     # routes installed by the CNI
ip addr show cali*           # Calico interfaces
```

## 6. Common pitfalls

- **`ingressClassName` missing or wrong.** Ingress resources sit ignored because no controller claims them.
- **No default Ingress class.** Set one with the `ingressclass.kubernetes.io/is-default-class: "true"` annotation on the IngressClass, or always set `ingressClassName` explicitly.
- **NetworkPolicy on the wrong selector.** Policies are additive and tied to `podSelector` — you may think you blocked something but the policy doesn't even apply.
- **CNI doesn't enforce NetworkPolicy.** If you're using Flannel, install Calico-for-policy or switch to a CNI that supports it.
- **Forgot egress for DNS.** Default-deny egress breaks DNS. Always allow port 53 to kube-dns.

## 7. Check yourself

1. What does an Ingress controller do that an Ingress resource doesn't?
2. Write the smallest possible NetworkPolicy that denies all ingress in a namespace.
3. Why is allowing egress to port 53 almost always necessary?
4. Where do CNI plugin configs live on a node?
5. How would you check whether the Ingress resource is being picked up by the controller?

## 8. Labs

- [Lab 19](../labs/README.md) — install ingress-nginx, create an Ingress with two host/path rules.
- [Lab 20](../labs/README.md) — default-deny NetworkPolicy, then allow only specific pods.
