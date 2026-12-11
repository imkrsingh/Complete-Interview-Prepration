# DV06. Ansible vs Terraform (Configuration Management vs Provisioning)

**Interview Answer (Simple):**
- **Terraform (Infrastructure Provisioning):** Declarative tool best for **creating/destroying cloud infrastructure** (VPCs, VMs, Load Balancers, Databases) and tracking state.
- **Ansible (Configuration Management):** Agentless (uses SSH) tool best for **configuring software inside servers** (installing packages, Nginx configs, OS hardening, running scripts).
- **Together:** Use Terraform to spin up EC2/VMs, then Ansible to configure them (or build immutable Docker/AMI images).

**Example:**
```text
Terraform -> Creates VPC, EC2 instances, RDS, S3
Ansible   -> SSHs into EC2, installs Node.js, Nginx, configures systemd
```

**Hindi Summary:**
**Terraform** cloud infrastructure (VMs, VPC, DB) create/manage karne ke liye best hai, jabki **Ansible** (SSH-based, agentless) un servers ke andar software/packages install aur configure karne ke liye use hota hai.
