# DV15. Kubernetes Security (`RBAC`, `ServiceAccounts` & `NetworkPolicies`)

**Interview Answer (Simple):**
- **RBAC (Role-Based Access Control):** Controls who can perform which actions (`get`, `list`, `create`, `delete`) on which K8s resources:
  - `Role` / `RoleBinding` -> scoped to a single **Namespace**.
  - `ClusterRole` / `ClusterRoleBinding` -> **cluster-wide** permissions.
- **`ServiceAccount`:** Identity used by Pods/apps inside the cluster (e.g., for calling the K8s API or assuming an AWS IAM role via IRSA).
- **`NetworkPolicy`:** Pod-level firewall rules restricting which Pods/namespaces can talk to each other (default in K8s allows all Pod-to-Pod traffic unless restricted).

**Example:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-to-db
spec:
  podSelector:
    matchLabels:
      app: postgres
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: node-api
```

**Hindi Summary:**
**RBAC** (`Role`/`ClusterRole` + Bindings) permissions control karta hai, **ServiceAccount** Pods ko identity deta hai, aur **NetworkPolicy** Pod-level firewall ki tarah kaam karke sirf allowed services ko DB/backend se baat karne deta hai.
