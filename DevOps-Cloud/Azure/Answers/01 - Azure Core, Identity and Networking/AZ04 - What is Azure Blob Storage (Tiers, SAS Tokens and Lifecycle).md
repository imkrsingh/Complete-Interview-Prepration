# AZ04. What is Azure Blob Storage (Tiers, SAS Tokens and Lifecycle)

**Interview Answer (Simple):**
**Azure Blob Storage** is Azure's scalable object storage for unstructured data like images, videos, logs, and backups (inside a Storage Account -> Container -> Blob). To optimize costs, it offers **Access Tiers**: **Hot** (frequent access), **Cool** (30+ days), **Cold** (90+ days), and **Archive** (offline, cheapest), managed automatically via **Lifecycle Management** rules. To let clients upload or download private files securely without sharing account keys, your backend generates time-limited **SAS (Shared Access Signature) Tokens**.

**Key Points:**
- **Redundancy Options:** `LRS` (single datacenter), `ZRS` (3 AZs in same region), `GRS` (cross-region backup).
- **SAS Token:** Temporary signed query string granting specific permissions (`read`, `write`) on a container/blob for a limited time.
- **User Delegation SAS:** Signed with Entra ID / Managed Identity instead of storage account keys (most secure).
- **Static Website Hosting:** Can host React/Vite SPAs directly from a `$web` container.

**Example:**
```text
Storage Account (mystorageprod)
└── Container (user-uploads, Private)
    └── Blob (avatars/user123.png) <-- Accessed via 5-min SAS Token
```

**Hindi Summary:**
Blob Storage Azure ka object storage hai (AWS S3 jaisa). Cost bachane ke liye Hot/Cool/Archive tiers aur Lifecycle rules use hote hain, aur temporary secure file access/upload ke liye SAS Tokens generate karte hain.
