# ⚡ Advance DevOps (K8s, Terraform, Nginx, SRE) — Complete Cheat Sheet (16 Q&As)

> Every single question from **Advance DevOps (K8s, Terraform, Nginx, SRE)** with its concise interview answer, Hindi recall, and direct link to the full file.

## General

### 1. [DV01. Kubernetes Architecture (Control Plane, Worker Nodes, Pods & ReplicaSets)](../DevOps-Cloud/Advance-DevOps/Answers/DV01%20-%20Kubernetes%20Architecture%20(Control%20Plane%2C%20Nodes%2C%20Pods%20and%20ReplicaSets).md)
**Kubernetes (K8s)** is a container orchestration platform that automates deploying, scaling, and managing containerized applications.
- **Control Plane (Master):** Manages cluster state via `kube-apiserver` (front door), `etcd` (key-value cluster store), `kube-scheduler` (assigns Pods to nodes), and `kube-controller-manager` (reconciles desired vs actual state).
- **Worker Nodes:** Run the actual workloads via `kubelet` (node agent), `kube-proxy` (network routing), and a container runtime (`containerd`).
- **Pod:** The smallest deployable unit in K8s (wraps 1 or more tightly coupled containers sharing network/storage).
- **ReplicaSet:** Ensures a specified number of identical Pod replicas are always running.

**Hindi Recall:** Kubernetes ek container orchestration tool hai. **Control Plane** (`apiserver`, `etcd`, `scheduler`, `controller-manager`) cluster manage karta hai, aur **Worker Nodes** (`kubelet`, `kube-proxy`, `containerd`) par **Pods** run hote hain. **ReplicaSet** ensure karta hai ki hamesha desired number of Pods alive rahein.

### 2. [DV02. Kubernetes Deployments, Services (ClusterIP, NodePort, LoadBalancer) & Ingress](../DevOps-Cloud/Advance-DevOps/Answers/DV02%20-%20Kubernetes%20Deployments%2C%20Services%20and%20Ingress.md)
- **Deployment:** Manages ReplicaSets declaratively, enabling zero-downtime **rolling updates** and instant **rollbacks**.
- **Service:** Gives Pods a stable IP/DNS name (since Pod IPs are ephemeral):
  - **`ClusterIP` (default):** Internal cluster-only access.
  - **`NodePort`:** Exposes the service on `<NodeIP>:<Port>` (30000–32767).
  - **`LoadBalancer`:** Provisions a cloud load balancer (AWS ELB / Azure LB).
- **Ingress:** HTTP/HTTPS Layer-7 router that maps domains/paths (`/api`, `/web`) to internal Services and handles TLS termination.

**Hindi Recall:** **Deployment** rolling updates aur rollbacks manage karta hai. **Service** Pods ko stable network endpoint deta hai (`ClusterIP` internal, `NodePort` node port par, `LoadBalancer` cloud LB par), aur **Ingress** domain/path-based HTTPS routing karta hai.

### 3. [DV03. Kubernetes ConfigMaps, Secrets, Probes & HPA (Auto-Scaling)](../DevOps-Cloud/Advance-DevOps/Answers/DV03%20-%20Kubernetes%20ConfigMaps%2C%20Secrets%2C%20Probes%20and%20HPA.md)
- **ConfigMap vs Secret:** `ConfigMap` stores non-sensitive config (`PORT`, `NODE_ENV`), while `Secret` stores sensitive data (`DB_PASSWORD`, `JWT_SECRET`, base64-encoded and encrypted at rest in `etcd`).
- **Health Probes:**
  - **`livenessProbe`:** Restarts the container if the app is deadlocked/unhealthy.
  - **`readinessProbe`:** Stops sending traffic to the Pod until it is ready (e.g., DB connected).
  - **`startupProbe`:** Delays liveness/readiness checks for slow-starting apps.
- **HPA (Horizontal Pod Autoscaler):** Automatically scales the number of Pod replicas up/down based on CPU, memory, or custom metrics.

**Hindi Recall:** `ConfigMap` non-sensitive config aur `Secret` passwords/keys store karta hai. `livenessProbe` crashed container restart karta hai, `readinessProbe` ready hone par hi traffic bhejta hai, aur **HPA** CPU/memory load ke hisaab se Pods auto-scale karta hai.

### 4. [DV04. Helm Charts & Kustomize (Kubernetes Package Management)](../DevOps-Cloud/Advance-DevOps/Answers/DV04%20-%20Helm%20Charts%20and%20Kustomize.md)
- **Helm:** The package manager for Kubernetes (like `npm` for Node). Bundles YAML templates + `values.yaml` into a reusable **Chart** for deploying across `dev`, `staging`, and `prod`, with built-in versioning and `helm rollback`.
- **Kustomize:** Built into `kubectl apply -k`; customizes plain YAML manifests using overlays/patches without templating syntax.

**Hindi Recall:** **Helm** Kubernetes ka package manager hai jo YAML templates aur `values.yaml` ko reuse karne aur `helm rollback` se version revert karne mein madad karta hai. **Kustomize** bina template syntax ke overlays se YAML customize karta hai.

### 5. [DV05. Terraform Basics (IaC, State File, Remote Backend & Modules)](../DevOps-Cloud/Advance-DevOps/Answers/DV05%20-%20Terraform%20Basics%20(IaC%2C%20State%20File%2C%20Remote%20Backend%20and%20Modules).md)
**Terraform** is a declarative **Infrastructure as Code (IaC)** tool that provisions cloud resources (VPCs, EC2, RDS, AKS) across AWS, Azure, and GCP using HCL.
- **Core Workflow:** `terraform init` (download providers) -> `terraform plan` (preview changes) -> `terraform apply` (create/update) -> `terraform destroy`.
- **State File (`terraform.tfstate`):** Tracks real-world resource mappings. In teams, store it in a **remote backend** (e.g., S3 + DynamoDB locking, or Azure Blob) so two engineers don't corrupt state simultaneously.
- **Modules:** Reusable infrastructure blocks (e.g., a standard VPC or EKS module).

**Hindi Recall:** **Terraform** ek declarative IaC tool hai jo code se cloud resources (`init` -> `plan` -> `apply`) banata hai. `terraform.tfstate` file current infra track karti hai, jise team mein **remote backend** (S3/Azure Blob + state locking) mein rakhna zaroori hota hai.

### 6. [DV06. Ansible vs Terraform (Configuration Management vs Provisioning)](../DevOps-Cloud/Advance-DevOps/Answers/DV06%20-%20Ansible%20vs%20Terraform.md)
- **Terraform (Infrastructure Provisioning):** Declarative tool best for **creating/destroying cloud infrastructure** (VPCs, VMs, Load Balancers, Databases) and tracking state.
- **Ansible (Configuration Management):** Agentless (uses SSH) tool best for **configuring software inside servers** (installing packages, Nginx configs, OS hardening, running scripts).
- **Together:** Use Terraform to spin up EC2/VMs, then Ansible to configure them (or build immutable Docker/AMI images).

**Hindi Recall:** **Terraform** cloud infrastructure (VMs, VPC, DB) create/manage karne ke liye best hai, jabki **Ansible** (SSH-based, agentless) un servers ke andar software/packages install aur configure karne ke liye use hota hai.

### 7. [DV07. CI/CD Deployment Strategies (Blue-Green, Canary, Rolling & Rollbacks)](../DevOps-Cloud/Advance-DevOps/Answers/DV07%20-%20CI-CD%20Deployment%20Strategies%20(Blue-Green%2C%20Canary%20and%20Rolling).md)
1. **Rolling Update:** Replaces old instances/Pods with new ones gradually (zero downtime, low extra cost, slower rollback).
2. **Blue-Green Deployment:** Runs two identical environments (`Blue` = live, `Green` = new). Test `Green`, then switch Load Balancer traffic 100% to `Green` (instant rollback by switching back to `Blue`).
3. **Canary Deployment:** Routes a small percentage (e.g., `5%`) of live traffic to the new version first, monitors errors/latency, then gradually increases to `100%`.
4. **Recreate:** Stops all old instances before starting new ones (causes downtime; only for non-prod/migrations).

**Hindi Recall:** **Rolling Update** dheere-dheere instances replace karta hai; **Blue-Green** mein 2 identical environments hote hain aur traffic switch hota hai (instant rollback); **Canary** mein pehle 5–10% users ko naya version dikhakar monitor karte hain aur fir 100% rollout karte hain.

### 8. [DV08. Nginx Reverse Proxy, Load Balancing, Rate Limiting & SSL/TLS](../DevOps-Cloud/Advance-DevOps/Answers/DV08%20-%20Nginx%20Reverse%20Proxy%2C%20Load%20Balancing%20and%20SSL-TLS.md)
**Nginx** sits in front of application servers (like Node.js) as a **reverse proxy**:
- **Reverse Proxy:** Forwards client requests to backend servers (`proxy_pass http://localhost:3000`) while hiding backend ports/topology.
- **Load Balancing:** Distributes requests across multiple backend instances (Round Robin, Least Connections, IP Hash).
- **SSL/TLS Termination:** Handles HTTPS encryption/decryption (e.g., with Let's Encrypt certificates) so Node stays fast on HTTP internally.
- **Caching, Gzip & Rate Limiting:** Serves static files directly, compresses responses, and blocks abusive traffic (`limit_req_zone`).

**Hindi Recall:** **Nginx Reverse Proxy** clients aur Node.js backend ke beech khada hota hai: yeh HTTPS/SSL handle karta hai, multiple backend instances par load balance karta hai, static files serve karta hai, aur rate limiting lagata hai.

### 9. [DV09. Essential Linux & Shell Commands for DevOps](../DevOps-Cloud/Advance-DevOps/Answers/DV09%20-%20Essential%20Linux%20and%20Shell%20Commands%20for%20DevOps.md)
Common Linux commands used daily for debugging servers and writing automation scripts:
- **Logs & Text Processing:** `tail -f app.log`, `grep -rn "ERROR" /var/log/`, `awk`, `sed`, `jq` (JSON parsing).
- **Processes & Services:** `ps aux`, `top` / `htop`, `kill -9 <PID>`, `systemctl status/restart nginx`, `journalctl -u node-app`.
- **Networking & Ports:** `ss -tulnp` / `netstat -tulnp` (open ports), `curl -i` (test HTTP), `dig` / `nslookup` (DNS), `traceroute`.
- **Disk & Permissions:** `df -h` (disk space), `du -sh *` (folder size), `chmod` (permissions), `chown` (ownership).

**Hindi Recall:** DevOps debugging ke liye daily Linux commands: logs ke liye `tail -f` aur `grep`, processes/services ke liye `ps aux`, `htop`, `systemctl`, open ports ke liye `ss -tulnp`, HTTP check ke liye `curl -i`, aur disk/permissions ke liye `df -h`, `chmod`, `chown`.

### 10. [DV10. Observability: Prometheus, Grafana, ELK/EFK & OpenTelemetry](../DevOps-Cloud/Advance-DevOps/Answers/DV10%20-%20Observability%20(Prometheus%2C%20Grafana%2C%20ELK%20and%20OpenTelemetry).md)
Observability rests on **Three Pillars** — **Metrics, Logs, and Traces**:
1. **Metrics (Prometheus + Grafana):** **Prometheus** scrapes time-series metrics (`/metrics` endpoint: CPU, memory, HTTP latency, error rates) and triggers alerts; **Grafana** visualizes them in dashboards.
2. **Centralized Logging (ELK / EFK Stack):** Collects logs from all containers/servers into **Elasticsearch**, shipped via **Logstash / Fluentd**, and searched in **Kibana** (or Grafana Loki).
3. **Distributed Tracing (OpenTelemetry + Jaeger/Tempo):** Tracks a single request across multiple microservices using a trace ID to pinpoint slow services.

**Hindi Recall:** Observability ke 3 pillars hain: **Metrics** (**Prometheus** data collect karta hai aur **Grafana** dashboard dikhata hai), **Logs** (**ELK/EFK** stack saare servers ke logs ek jagah search karne deta hai), aur **Traces** (**OpenTelemetry** microservices ke beech request track karta hai).

### 11. [DV11. DevSecOps: Container Scanning, Secrets Management & Least Privilege](../DevOps-Cloud/Advance-DevOps/Answers/DV11%20-%20DevSecOps%20(Container%20Scanning%2C%20Secrets%20and%20Least%20Privilege).md)
**DevSecOps** integrates security checks directly into CI/CD pipelines ("Shift Left"):
- **Container & Dependency Scanning:** Scan images for CVEs using **Trivy** or **Snyk**, and dependencies via `npm audit`; run containers as a **non-root user** with minimal base images (`alpine` / `distroless`).
- **Secrets Management:** Never commit `.env` or API keys to Git. Use **HashiCorp Vault**, **AWS Secrets Manager**, or **Azure Key Vault** + secret scanning (`gitleaks`) in CI.
- **Least Privilege (IAM / RBAC):** Grant services and CI runners only the exact permissions they need (e.g., OIDC short-lived tokens in GitHub Actions instead of static AWS keys).

**Hindi Recall:** **DevSecOps** mein security ko CI/CD pipeline ka hissa banate hain: Docker images aur packages ko **Trivy/Snyk** se scan karna, secrets ko Git mein na rakhkar **Vault / Secrets Manager** mein store karna, aur **Least Privilege** follow karna.

### 12. [DV12. SLIs, SLOs, SLAs & Incident Postmortems (SRE Basics)](../DevOps-Cloud/Advance-DevOps/Answers/DV12%20-%20SLIs%2C%20SLOs%2C%20SLAs%20and%20Incident%20Postmortems.md)
- **SLI (Service Level Indicator):** A measurable metric of service health (e.g., `99.95%` successful HTTP requests, or p95 latency `< 200ms`).
- **SLO (Service Level Objective):** Internal reliability target for an SLI (e.g., "99.9% uptime per month") — leaves an **Error Budget** (`0.1%` allowed downtime for releases/experiments).
- **SLA (Service Level Agreement):** External legal contract with customers defining penalties/refunds if uptime drops below a stricter threshold (e.g., `99.5%`).
- **Blameless Postmortem:** After an outage, document root cause, timeline, impact, and action items to prevent recurrence — focusing on fixing systems, not blaming people.

**Hindi Recall:** **SLI** actual metric hai (jaise uptime % ya latency), **SLO** team ka internal target hai (Error Budget ke saath), aur **SLA** customer ke saath legal contract hai. Outage ke baad **Blameless Postmortem** mein system gaps aur prevention steps likhte hain.

### 13. [DV13. Kubernetes Troubleshooting (`CrashLoopBackOff`, `OOMKilled`, `ImagePullBackOff`, `Pending`)](../DevOps-Cloud/Advance-DevOps/Answers/DV13%20-%20Kubernetes%20Troubleshooting%20(CrashLoopBackOff%2C%20OOMKilled%2C%20Pending).md)
Common Pod failure states and how to debug them with `kubectl`:
1. **`CrashLoopBackOff`:** Container starts, crashes, and K8s keeps restarting it with exponential backoff. Fix: check `kubectl logs <pod> --previous` for app errors, missing env vars, or failing `livenessProbe`.
2. **`OOMKilled` (Exit Code 137):** Container exceeded its memory `limits`. Fix: inspect memory leaks or increase `resources.limits.memory`.
3. **`ImagePullBackOff` / `ErrImagePull`:** Wrong image tag, typo, or missing `imagePullSecrets` for a private registry.
4. **`Pending`:** Scheduler cannot place the Pod due to insufficient CPU/memory on nodes, node taints, or unbound PVC.

**Hindi Recall:** `CrashLoopBackOff` mein app crash ho rahi hoti hai (`kubectl logs --previous` dekhein), `OOMKilled` (Exit 137) memory limit cross hone par aata hai, `ImagePullBackOff` galat image tag/registry auth ki wajah se, aur `Pending` node resources kam hone par aata hai.

### 14. [DV14. Kubernetes Storage (`PV`, `PVC`, `StorageClass`), `StatefulSets` & `DaemonSets`](../DevOps-Cloud/Advance-DevOps/Answers/DV14%20-%20Kubernetes%20Storage%20(PV%2C%20PVC)%2C%20StatefulSets%20and%20DaemonSets.md)
- **Persistent Storage (`PV`, `PVC`, `StorageClass`):** Containers are ephemeral; **PersistentVolume (PV)** is cluster storage, **PersistentVolumeClaim (PVC)** is a Pod's request for storage, and **StorageClass** dynamically provisions cloud disks (e.g., AWS EBS, Azure Disk).
- **`Deployment` vs `StatefulSet`:** `Deployment` is for **stateless** apps (interchangeable Pods, random names). `StatefulSet` is for **stateful** apps (Postgres, Redis, Kafka) giving stable hostnames (`db-0`, `db-1`), ordered startup/scaling, and dedicated PVCs per Pod.
- **`DaemonSet`:** Ensures **exactly one Pod** runs on **every node** (used for log collectors like Fluentd, Prometheus node-exporter).

**Hindi Recall:** Data persist rakhne ke liye `PV`, `PVC`, aur `StorageClass` use hote hain. Stateless apps ke liye **Deployment**, stateful apps (DBs) ke liye stable IDs/storage ke saath **StatefulSet**, aur har node par 1 Pod chalane ke liye **DaemonSet** use hota hai.

### 15. [DV15. Kubernetes Security (`RBAC`, `ServiceAccounts` & `NetworkPolicies`)](../DevOps-Cloud/Advance-DevOps/Answers/DV15%20-%20Kubernetes%20Security%20(RBAC%2C%20ServiceAccounts%20and%20NetworkPolicies).md)
- **RBAC (Role-Based Access Control):** Controls who can perform which actions (`get`, `list`, `create`, `delete`) on which K8s resources:
  - `Role` / `RoleBinding` -> scoped to a single **Namespace**.
  - `ClusterRole` / `ClusterRoleBinding` -> **cluster-wide** permissions.
- **`ServiceAccount`:** Identity used by Pods/apps inside the cluster (e.g., for calling the K8s API or assuming an AWS IAM role via IRSA).
- **`NetworkPolicy`:** Pod-level firewall rules restricting which Pods/namespaces can talk to each other (default in K8s allows all Pod-to-Pod traffic unless restricted).

**Hindi Recall:** **RBAC** (`Role`/`ClusterRole` + Bindings) permissions control karta hai, **ServiceAccount** Pods ko identity deta hai, aur **NetworkPolicy** Pod-level firewall ki tarah kaam karke sirf allowed services ko DB/backend se baat karne deta hai.

### 16. [DV16. Jenkins Pipeline (`Jenkinsfile`) & GitLab CI Basics](../DevOps-Cloud/Advance-DevOps/Answers/DV16%20-%20Jenkins%20Pipeline%20(Jenkinsfile)%20and%20GitLab%20CI%20Basics.md)
- **Jenkins (`Jenkinsfile`):** Open-source CI/CD automation server supporting **Declarative** (structured `pipeline { agent any; stages { ... } }`, recommended) and **Scripted** (Groovy-based `node { ... }`) pipelines. Supports shared libraries, agents/workers, and credentials binding.
- **GitLab CI (`.gitlab-ci.yml`):** Built-in CI/CD using stages (`build`, `test`, `deploy`), Docker-based runners, artifacts, and environment rules.
- **Key CI/CD Best Practices:** Cache dependencies (`node_modules`), fail fast on lint/unit tests, run security scans (Trivy), and require manual approval for production deploys.

**Hindi Recall:** **Jenkins** mein `Jenkinsfile` (Declarative `pipeline {}` ya Scripted Groovy) ke through Build, Test, aur Deploy stages automate hote hain, aur **GitLab CI** mein `.gitlab-ci.yml` ke through runners par stages run kiye jaate hain.

