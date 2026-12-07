# AP02. Securing Azure Blob Storage and Uploading Files via SAS Tokens

**Interview Answer (Simple):**
Never expose Storage Account Keys to clients or enable anonymous public access on production Blob containers. Instead, disable **Allow Blob Anonymous Access**, serve private assets through **Azure Front Door** (using Private Link / Managed Identity), and use **User Delegation SAS Tokens** for direct browser uploads. Your Node.js backend authenticates the user, generates a short-lived SAS URL (e.g., 2 minutes, write-only for one specific blob path), and the frontend uploads directly to Azure Blob Storage.

**Key Points:**
- **User Delegation SAS:** Signed with Entra ID / Managed Identity—much safer than Account SAS because no master storage key is used.
- **Least Privilege SAS:** Restrict permissions (`c` create / `w` write only), IP range, HTTPS-only (`https`), and short expiry.
- **CORS Rules:** Configure Blob service CORS to allow `PUT` only from your exact frontend origin.
- **Network Security:** Restrict Storage Account firewall to your VNet / Private Endpoint when possible.

**Example:**
```text
1. React -> POST /api/upload-sas (JWT Auth) -> Node.js (Managed Identity) generates 2-min SAS URL
2. React -> PUT https://mystorage.blob.core.windows.net/uploads/file.pdf?<sas-token>
3. Event Grid -> Triggers Azure Function for virus scan / thumbnail generation
```

**Hindi Summary:**
Blob Storage ko private rakhein aur kabhi Storage Account Key frontend par na bhejein. Direct upload ke liye Node.js backend se short-lived User Delegation SAS Token generate karke browser se direct Blob Storage par PUT karwayein.
