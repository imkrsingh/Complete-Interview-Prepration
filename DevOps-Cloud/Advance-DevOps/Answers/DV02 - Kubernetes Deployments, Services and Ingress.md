# DV02. Kubernetes Deployments, Services (ClusterIP, NodePort, LoadBalancer) & Ingress

**Interview Answer (Simple):**
- **Deployment:** Manages ReplicaSets declaratively, enabling zero-downtime **rolling updates** and instant **rollbacks**.
- **Service:** Gives Pods a stable IP/DNS name (since Pod IPs are ephemeral):
  - **`ClusterIP` (default):** Internal cluster-only access.
  - **`NodePort`:** Exposes the service on `<NodeIP>:<Port>` (30000–32767).
  - **`LoadBalancer`:** Provisions a cloud load balancer (AWS ELB / Azure LB).
- **Ingress:** HTTP/HTTPS Layer-7 router that maps domains/paths (`/api`, `/web`) to internal Services and handles TLS termination.

**Example:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-svc
spec:
  type: ClusterIP
  selector:
    app: node-api
  ports:
    - port: 80
      targetPort: 3000
```

**Hindi Summary:**
**Deployment** rolling updates aur rollbacks manage karta hai. **Service** Pods ko stable network endpoint deta hai (`ClusterIP` internal, `NodePort` node port par, `LoadBalancer` cloud LB par), aur **Ingress** domain/path-based HTTPS routing karta hai.
