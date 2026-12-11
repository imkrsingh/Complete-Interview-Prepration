# DV04. Helm Charts & Kustomize (Kubernetes Package Management)

**Interview Answer (Simple):**
- **Helm:** The package manager for Kubernetes (like `npm` for Node). Bundles YAML templates + `values.yaml` into a reusable **Chart** for deploying across `dev`, `staging`, and `prod`, with built-in versioning and `helm rollback`.
- **Kustomize:** Built into `kubectl apply -k`; customizes plain YAML manifests using overlays/patches without templating syntax.

**Example:**
```bash
helm upgrade --install my-api ./chart -f values-prod.yaml
helm rollback my-api 1
```

**Hindi Summary:**
**Helm** Kubernetes ka package manager hai jo YAML templates aur `values.yaml` ko reuse karne aur `helm rollback` se version revert karne mein madad karta hai. **Kustomize** bina template syntax ke overlays se YAML customize karta hai.
