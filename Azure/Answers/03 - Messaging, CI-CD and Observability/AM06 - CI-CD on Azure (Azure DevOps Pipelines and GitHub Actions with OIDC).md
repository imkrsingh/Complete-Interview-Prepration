# AM06. CI-CD on Azure (Azure DevOps Pipelines and GitHub Actions with OIDC)

**Interview Answer (Simple):**
You can automate deployments to Azure using either **GitHub Actions** or **Azure DevOps Pipelines (`azure-pipelines.yml`)**. The modern security best practice in both is **OIDC / Workload Identity Federation**—where the pipeline authenticates to Microsoft Entra ID using short-lived tokens instead of storing long-lived Client Secrets. On merge to `main`, the pipeline runs tests, builds and pushes a Docker image to **ACR**, and deploys to **App Service (staging slot)** or **Container Apps**.

**Key Points:**
- **Workload Identity Federation (OIDC):** Zero expiring service principal secrets in GitHub/Azure DevOps.
- **Multi-Stage Pipelines:** `Build & Test` -> `Push to ACR` -> `Deploy to Staging` -> `Manual Approval / Slot Swap to Prod`.
- **Frontend Deployment:** Deploy React/Next.js static sites to **Azure Static Web Apps** or **Blob Storage `$web` + Front Door** with cache purge.

**Example:**
```yaml
- uses: azure/login@v2
  with:
    client-id: ${{ secrets.AZURE_CLIENT_ID }}
    tenant-id: ${{ secrets.AZURE_TENANT_ID }}
    subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
```

**Hindi Summary:**
Azure par CI/CD ke liye GitHub Actions ya Azure DevOps Pipelines use karte hain. Security ke liye static secret keys ke bajay OIDC (Workload Identity Federation) se login karke ACR/App Service par deploy karte hain.
