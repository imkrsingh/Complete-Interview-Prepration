# DV14. Kubernetes Storage (`PV`, `PVC`, `StorageClass`), `StatefulSets` & `DaemonSets`

**Interview Answer (Simple):**
- **Persistent Storage (`PV`, `PVC`, `StorageClass`):** Containers are ephemeral; **PersistentVolume (PV)** is cluster storage, **PersistentVolumeClaim (PVC)** is a Pod's request for storage, and **StorageClass** dynamically provisions cloud disks (e.g., AWS EBS, Azure Disk).
- **`Deployment` vs `StatefulSet`:** `Deployment` is for **stateless** apps (interchangeable Pods, random names). `StatefulSet` is for **stateful** apps (Postgres, Redis, Kafka) giving stable hostnames (`db-0`, `db-1`), ordered startup/scaling, and dedicated PVCs per Pod.
- **`DaemonSet`:** Ensures **exactly one Pod** runs on **every node** (used for log collectors like Fluentd, Prometheus node-exporter).

**Example:**
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-pvc
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 10Gi
```

**Hindi Summary:**
Data persist rakhne ke liye `PV`, `PVC`, aur `StorageClass` use hote hain. Stateless apps ke liye **Deployment**, stateful apps (DBs) ke liye stable IDs/storage ke saath **StatefulSet**, aur har node par 1 Pod chalane ke liye **DaemonSet** use hota hai.
