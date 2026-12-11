# DV03. Kubernetes ConfigMaps, Secrets, Probes & HPA (Auto-Scaling)

**Interview Answer (Simple):**
- **ConfigMap vs Secret:** `ConfigMap` stores non-sensitive config (`PORT`, `NODE_ENV`), while `Secret` stores sensitive data (`DB_PASSWORD`, `JWT_SECRET`, base64-encoded and encrypted at rest in `etcd`).
- **Health Probes:**
  - **`livenessProbe`:** Restarts the container if the app is deadlocked/unhealthy.
  - **`readinessProbe`:** Stops sending traffic to the Pod until it is ready (e.g., DB connected).
  - **`startupProbe`:** Delays liveness/readiness checks for slow-starting apps.
- **HPA (Horizontal Pod Autoscaler):** Automatically scales the number of Pod replicas up/down based on CPU, memory, or custom metrics.

**Example:**
```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 5
  periodSeconds: 10
```

**Hindi Summary:**
`ConfigMap` non-sensitive config aur `Secret` passwords/keys store karta hai. `livenessProbe` crashed container restart karta hai, `readinessProbe` ready hone par hi traffic bhejta hai, aur **HPA** CPU/memory load ke hisaab se Pods auto-scale karta hai.
