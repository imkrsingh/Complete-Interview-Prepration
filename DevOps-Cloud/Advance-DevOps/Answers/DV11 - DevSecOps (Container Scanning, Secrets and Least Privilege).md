# DV11. DevSecOps: Container Scanning, Secrets Management & Least Privilege

**Interview Answer (Simple):**
**DevSecOps** integrates security checks directly into CI/CD pipelines ("Shift Left"):
- **Container & Dependency Scanning:** Scan images for CVEs using **Trivy** or **Snyk**, and dependencies via `npm audit`; run containers as a **non-root user** with minimal base images (`alpine` / `distroless`).
- **Secrets Management:** Never commit `.env` or API keys to Git. Use **HashiCorp Vault**, **AWS Secrets Manager**, or **Azure Key Vault** + secret scanning (`gitleaks`) in CI.
- **Least Privilege (IAM / RBAC):** Grant services and CI runners only the exact permissions they need (e.g., OIDC short-lived tokens in GitHub Actions instead of static AWS keys).

**Example:**
```yaml
# GitHub Actions: Scan Docker image with Trivy before pushing
- name: Run Trivy vulnerability scanner
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: "my-api:${{ github.sha }}"
    severity: "CRITICAL,HIGH"
```

**Hindi Summary:**
**DevSecOps** mein security ko CI/CD pipeline ka hissa banate hain: Docker images aur packages ko **Trivy/Snyk** se scan karna, secrets ko Git mein na rakhkar **Vault / Secrets Manager** mein store karna, aur **Least Privilege** follow karna.
