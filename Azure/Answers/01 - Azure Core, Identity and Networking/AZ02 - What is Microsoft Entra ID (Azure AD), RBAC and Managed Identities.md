# AZ02. What is Microsoft Entra ID (Azure AD), RBAC and Managed Identities

**Interview Answer (Simple):**
**Microsoft Entra ID** (formerly Azure Active Directory) is Azure's identity and authentication service for users, groups, and applications. **RBAC (Role-Based Access Control)** assigns permissions (like `Reader`, `Contributor`, or `Storage Blob Data Reader`) at a specific scope (Subscription, Resource Group, or Resource). Instead of storing secrets or connection strings in your Node.js app, you enable a **Managed Identity** on App Service, VM, or AKS so Azure automatically provides short-lived tokens to access Key Vault, Storage, or SQL securely.

**Key Points:**
- **Entra ID:** Handles SSO, OAuth2/OIDC, MFA, and Service Principals.
- **RBAC Scopes:** Inherited top-down: Management Group -> Subscription -> Resource Group -> Resource.
- **System-Assigned vs User-Assigned Managed Identity:** System-assigned is tied to one resource's lifecycle; User-assigned can be shared across multiple apps/VMs.
- **Best Practice:** Use `DefaultAzureCredential` from `@azure/identity` in Node.js—works locally with Azure CLI and in prod with Managed Identity.

**Example:**
```js
import { DefaultAzureCredential } from "@azure/identity";
import { SecretClient } from "@azure/keyvault-secrets";

// Uses Managed Identity in Azure, az login locally (zero secrets in code)
const client = new SecretClient("https://kv-prod.vault.azure.net", new DefaultAzureCredential());
```

**Hindi Summary:**
Entra ID (purana Azure AD) identity service hai, aur RBAC permissions control karta hai. Production mein secrets hardcode karne ke bajay Managed Identity use karte hain taaki Node.js app bina password ke Key Vault ya Storage access kar sake.
