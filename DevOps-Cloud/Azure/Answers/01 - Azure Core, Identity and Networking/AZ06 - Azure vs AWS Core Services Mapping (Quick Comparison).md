# AZ06. Azure vs AWS Core Services Mapping (Quick Comparison)

**Interview Answer (Simple):**
Many backend developers already know AWS and get asked to compare Azure equivalents in interviews. While the cloud concepts are identical, Azure groups resources inside **Resource Groups**, uses **Entra ID** for identity, **App Service** for PaaS web apps, **Blob Storage** for object storage, **Service Bus** for enterprise messaging, and **Key Vault** for secrets. Knowing this 1-to-1 mapping lets you design architectures confidently on either cloud.

**Key Points:**
- **Identity:** AWS IAM → **Microsoft Entra ID + RBAC + Managed Identity**
- **Networking:** AWS VPC / SG → **Azure VNet / NSG**
- **Storage:** AWS S3 → **Azure Blob Storage**
- **Compute / Containers:** EC2 / Lambda / ECS / EKS → **Azure VM / Functions / Container Apps / AKS** (+ **App Service** PaaS)
- **Databases & Cache:** RDS / DynamoDB / ElastiCache → **Azure SQL / Cosmos DB / Azure Cache for Redis**
- **Messaging & Secrets:** SQS+SNS / Secrets Manager → **Service Bus + Event Grid / Key Vault**

**Example:**
```text
AWS                          Azure
-----------------------------------------------------------
IAM + Roles              ->  Entra ID + Managed Identity
S3 + CloudFront          ->  Blob Storage + Front Door
EC2 / ECS Fargate / EKS  ->  VM / Container Apps / AKS
Lambda + API Gateway     ->  Azure Functions + APIM
SQS / SNS                ->  Service Bus / Event Grid
CloudWatch + Secrets Mgr ->  Azure Monitor + Key Vault
```

**Hindi Summary:**
Agar aapko AWS aata hai toh Azure samajhna easy hai: S3 = Blob Storage, IAM = Entra ID + Managed Identity, Lambda = Azure Functions, ECS Fargate = Container Apps, SQS/SNS = Service Bus/Event Grid, aur Secrets Manager = Key Vault.
