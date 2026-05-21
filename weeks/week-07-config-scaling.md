# Week 7 — Configuration, Secrets, Scaling

**Goal:** Inject configuration into containers cleanly. Manage secrets safely. Set up autoscaling.

**Est. time:** 7 hours.

---

## 1. ConfigMaps

ConfigMaps hold non-secret key/value data. Three ways to create one:

```bash
k create configmap app-cfg --from-literal=LOG_LEVEL=info --from-literal=ENV=prod
k create configmap app-cfg --from-file=./config.properties
k create configmap app-cfg --from-env-file=./app.env
```

A manifest looks like:

```yaml
apiVersion: v1
kind: ConfigMap
metadata: { name: app-cfg }
data:
  LOG_LEVEL: info
  ENV: prod
  config.properties: |
    db.host=db.svc
    db.port=5432
```

### Consume in a Pod

**As env vars (one at a time):**

```yaml
env:
  - name: LOG_LEVEL
    valueFrom:
      configMapKeyRef:
        name: app-cfg
        key: LOG_LEVEL
```

**As env vars (all keys at once):**

```yaml
envFrom:
  - configMapRef:
      name: app-cfg
```

**As a file (mounted volume):**

```yaml
volumes:
  - name: cfg
    configMap:
      name: app-cfg
containers:
  - name: app
    volumeMounts:
      - { name: cfg, mountPath: /etc/app }
```

Each key becomes a file at `/etc/app/<key>`. Volume mounts hot-update when the ConfigMap changes (delay ~60s); env vars do not — you must restart the pod.

## 2. Secrets

Secrets are ConfigMaps for sensitive data. The data is **base64-encoded, not encrypted** — anyone with API access can read it. Real protection comes from RBAC and from enabling **encryption at rest** on the apiserver.

```bash
k create secret generic db-creds \
  --from-literal=username=admin \
  --from-literal=password='S3cret!'
```

```yaml
apiVersion: v1
kind: Secret
metadata: { name: db-creds }
type: Opaque
data:
  username: YWRtaW4=          # base64 of "admin"
  password: UzNjcmV0IQ==      # base64 of "S3cret!"
```

Consume the same way as a ConfigMap, but with `secretKeyRef` / `secret:` volume.

### Secret types

| Type | Used for |
| --- | --- |
| `Opaque` | generic key/value secrets (default) |
| `kubernetes.io/tls` | TLS certs (keys: `tls.crt`, `tls.key`) |
| `kubernetes.io/dockerconfigjson` | image pull credentials |
| `kubernetes.io/service-account-token` | auto-generated for ServiceAccounts |

Image pull secret:

```bash
k create secret docker-registry regcred \
  --docker-server=ghcr.io \
  --docker-username=<user> \
  --docker-password=<pat> \
  --docker-email=<email>

# Then reference in a Pod:
spec:
  imagePullSecrets:
    - name: regcred
```

## 3. ServiceAccounts

Every Pod runs as a ServiceAccount. The default one is, unsurprisingly, named `default`.

```bash
k create serviceaccount ci-runner
k -n team-a create rolebinding ci-runner-read \
  --role=pod-reader --serviceaccount=team-a:ci-runner
```

Assign in a Pod:

```yaml
spec:
  serviceAccountName: ci-runner
  automountServiceAccountToken: true   # default
```

A token for the SA is mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token` — that's how in-cluster apps talk to the API.

## 4. SecurityContext (the small parts you need)

```yaml
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
    - name: app
      image: my-app:1.0
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
          add: ["NET_BIND_SERVICE"]
```

You won't need to write a 30-line PodSecurityPolicy on the exam — but you should be able to set runAsUser, fsGroup, readOnlyRootFilesystem.

## 5. Horizontal Pod Autoscaler (HPA)

HPA scales a Deployment up/down based on metrics (CPU by default). It needs the **metrics-server** installed:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl top nodes
kubectl top pods
```

Create an HPA imperatively:

```bash
k autoscale deployment web --cpu-percent=70 --min=2 --max=10
```

Manifest:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: web-hpa }
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

For HPA to work the target Deployment's containers **must have CPU requests set** — utilization is a percentage of the request.

Inspect:

```bash
k get hpa
k describe hpa web-hpa
```

## 6. Common pitfalls

- **ConfigMap not picked up.** Pod was started before the ConfigMap existed → env vars empty. Restart the pod (or delete it and let the Deployment recreate).
- **Secret data not base64.** A literal `password: secret123` in YAML must be base64-encoded; otherwise it's rejected. `--from-literal` does the encoding for you.
- **HPA at 0/0%.** Metrics-server isn't running, or the target has no CPU requests. Check `k top pods`.
- **imagePullSecret not referenced.** You created it but didn't add it to the Pod spec; ImagePullBackOff continues.
- **Mounted Secret with the wrong key.** The file at the mount path is empty because the key name didn't match.

## 7. Check yourself

1. Three ways to make a ConfigMap from the CLI.
2. How does a Secret differ from a ConfigMap in terms of security?
3. What does HPA need to make CPU utilization scaling work?
4. Where's the auto-mounted ServiceAccount token inside a pod?
5. How do you scale a Deployment manually in one command?

## 8. Labs

- [Lab 14](../labs/README.md) — ConfigMap + Secret + env injection.
- [Lab 16](../labs/README.md) — HPA on a Deployment.
