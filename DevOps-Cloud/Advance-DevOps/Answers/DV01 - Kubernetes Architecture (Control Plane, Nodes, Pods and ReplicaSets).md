# DV01. Kubernetes Architecture (Control Plane, Worker Nodes, Pods & ReplicaSets)

**Interview Answer (Simple):**
**Kubernetes (K8s)** is a container orchestration platform that automates deploying, scaling, and managing containerized applications.
- **Control Plane (Master):** Manages cluster state via `kube-apiserver` (front door), `etcd` (key-value cluster store), `kube-scheduler` (assigns Pods to nodes), and `kube-controller-manager` (reconciles desired vs actual state).
- **Worker Nodes:** Run the actual workloads via `kubelet` (node agent), `kube-proxy` (network routing), and a container runtime (`containerd`).
- **Pod:** The smallest deployable unit in K8s (wraps 1 or more tightly coupled containers sharing network/storage).
- **ReplicaSet:** Ensures a specified number of identical Pod replicas are always running.

**Example:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-pod
spec:
  containers:
    - name: node-api
      image: my-api:1.0
      ports:
        - containerPort: 3000
```

**Hindi Summary:**
Kubernetes ek container orchestration tool hai. **Control Plane** (`apiserver`, `etcd`, `scheduler`, `controller-manager`) cluster manage karta hai, aur **Worker Nodes** (`kubelet`, `kube-proxy`, `containerd`) par **Pods** run hote hain. **ReplicaSet** ensure karta hai ki hamesha desired number of Pods alive rahein.
