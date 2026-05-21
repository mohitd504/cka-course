# Week 10 — Storage

**Goal:** Understand the volume lifecycle — Volume → PV → PVC → StorageClass → consumed in a Pod or StatefulSet.

**Est. time:** 6 hours.

---

## 1. Why this is harder than it looks

Containers are ephemeral. A volume gives the container a place to write that survives container restarts. A **persistent volume** survives Pod death.

There are three layers:

| Layer | Who owns it |
| --- | --- |
| **Volume** (in a Pod spec) | Pod author. Lives and dies with the pod. |
| **PersistentVolume (PV)** | Cluster admin or dynamic provisioner. Cluster-scoped. |
| **PersistentVolumeClaim (PVC)** | App author. Namespaced. Requests storage from a PV/StorageClass. |
| **StorageClass** | Cluster admin. Describes how PVs get dynamically created. |

The Pod doesn't reference the PV directly — it references a PVC, which is bound to a PV.

## 2. Quick non-persistent volumes

```yaml
spec:
  containers:
    - name: app
      image: nginx
      volumeMounts:
        - { name: cache, mountPath: /cache }
        - { name: cfg,   mountPath: /etc/cfg }
  volumes:
    - name: cache
      emptyDir: {}                # gone when pod dies
    - name: cfg
      configMap: { name: app-cfg }
```

Common ones:

| Type | Purpose |
| --- | --- |
| `emptyDir` | Scratch space; lives with the Pod. |
| `hostPath` | Mounts a path from the node FS. Avoid in production. |
| `configMap` / `secret` | Inject config or secrets as files. |
| `projected` | Combines multiple sources into one mount. |

## 3. PersistentVolumes (PV) and Claims (PVC)

### A static PV

```yaml
apiVersion: v1
kind: PersistentVolume
metadata: { name: pv-1 }
spec:
  capacity: { storage: 5Gi }
  volumeMode: Filesystem            # or Block
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath: { path: /data/pv-1 }    # for local test clusters only
```

### A PVC binding to it

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: data, namespace: team-a }
spec:
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 5Gi } }
  storageClassName: manual
```

The cluster finds a PV that:

- has `storageClassName: manual`,
- has `accessModes` matching,
- has capacity ≥ 5Gi,
- is currently `Available`.

When matched, the PV's `status.phase` flips to `Bound`.

### Use the PVC in a Pod

```yaml
spec:
  containers:
    - name: app
      image: nginx
      volumeMounts:
        - { name: data, mountPath: /usr/share/nginx/html }
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data
```

## 4. Access modes (memorize)

| Mode | Acronym | Meaning |
| --- | --- | --- |
| ReadWriteOnce | `RWO` | Mounted read-write by a single **node** |
| ReadOnlyMany | `ROX` | Mounted read-only by many nodes |
| ReadWriteMany | `RWX` | Mounted read-write by many nodes (NFS, CephFS) |
| ReadWriteOncePod | `RWOP` | Mounted read-write by a single **Pod** (newer, stricter) |

Most block storage (EBS, GCE PD, local SSD) is RWO. NFS-style storage gives you RWX.

## 5. Reclaim policy

What happens to the PV when its PVC is deleted?

| Policy | Behavior |
| --- | --- |
| `Retain` | PV stays, data stays, admin must manually clean up and recycle. |
| `Delete` | PV (and the underlying volume) is deleted. The default for dynamically provisioned PVs. |
| `Recycle` | Deprecated. Don't use. |

## 6. StorageClass and dynamic provisioning

You rarely create static PVs in production. Instead you define a **StorageClass**, and PVCs that reference it cause a PV to be created on demand.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata: { name: standard }
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
  fsType: ext4
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Delete
```

| Field | Why it matters |
| --- | --- |
| `provisioner` | Which CSI/in-tree driver creates the volume |
| `volumeBindingMode: WaitForFirstConsumer` | Wait to provision until a Pod that uses the PVC is scheduled — avoids creating a volume in the wrong AZ |
| `reclaimPolicy` | Inherited by PVs created from this class |

A PVC then references this class:

```yaml
spec:
  storageClassName: standard
  accessModes: [ReadWriteOnce]
  resources: { requests: { storage: 10Gi } }
```

Mark a StorageClass as default with:

```bash
k annotate sc standard storageclass.kubernetes.io/is-default-class=true
```

PVCs that omit `storageClassName` get the default class.

## 7. StatefulSets and volumeClaimTemplates

A StatefulSet uses `volumeClaimTemplates` to create a unique PVC per pod:

```yaml
volumeClaimTemplates:
  - metadata: { name: data }
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: standard
      resources: { requests: { storage: 5Gi } }
```

For 3 replicas, you get PVCs `data-app-0`, `data-app-1`, `data-app-2`. Scale down does **not** delete the PVCs — that's intentional, so you don't lose data on accidental scale-down.

## 8. Common pitfalls

- **PVC stuck in `Pending`.** No PV matches (size, accessMode, class). Or no default StorageClass.
- **Class name mismatch.** `storageClassName: ""` is *not* the same as omitting it. `""` means "no class".
- **`WaitForFirstConsumer`** + a PVC with no Pod yet → PVC stays Pending until a Pod uses it. That's intentional.
- **Reclaim `Delete` on accidentally deleted PVC** → data gone, no recovery.
- **Wrong access mode for the workload.** A Deployment with multiple replicas using an RWO volume will only schedule pods on one node.

## 9. Check yourself

1. Draw the lifecycle: Pod → PVC → PV → underlying volume.
2. Difference between `RWO` and `RWX`?
3. What does `WaitForFirstConsumer` do, and why?
4. What happens to PVCs when you scale a StatefulSet down?
5. How do you mark a StorageClass as default?

## 10. Labs

- [Lab 21](../labs/README.md) — StorageClass + PVC + StatefulSet with dynamic provisioning.
