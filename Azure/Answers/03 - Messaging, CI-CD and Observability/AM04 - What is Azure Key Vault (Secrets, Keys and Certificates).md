# AM04. What is Azure Key Vault (Secrets, Keys and Certificates)

**Interview Answer (Simple):**
**Azure Key Vault** is a secure cloud vault for storing **Secrets** (DB connection strings, JWT keys, API tokens), **Cryptographic Keys** (for encryption), and **SSL/TLS Certificates** (with auto-renewal). Instead of putting secrets in `.env` files or App Settings, your Node.js app uses a **Managed Identity** with RBAC (`Key Vault Secrets User`) to read secrets securely—or App Service can reference Key Vault secrets directly using `@Microsoft.KeyVault(...)` syntax.

**Key Points:**
- **RBAC Access Model:** Prefer **Azure RBAC** over legacy Vault Access Policies for cleaner, granular permissions.
- **Soft Delete & Purge Protection:** Enabled to prevent accidental or malicious permanent deletion of keys/secrets.
- **Key Vault References:** App Service & Container Apps can inject Key Vault secrets directly into `process.env` without SDK code changes.
- **Rotation:** Integrates with Event Grid to notify or trigger rotation workflows before secrets/certs expire.

**Example:**
```text
App Service Setting:
DB_PASSWORD = @Microsoft.KeyVault(SecretUri=https://kv-prod.vault.azure.net/secrets/db-pass/)
(Fetched automatically via Managed Identity!)
```

**Hindi Summary:**
Azure Key Vault secrets, encryption keys aur SSL certificates ko safely store karta hai. App Service ya AKS Managed Identity ke through bina password ke Key Vault se secrets read kar sakte hain.
