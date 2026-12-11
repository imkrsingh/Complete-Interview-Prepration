# DV05. Terraform Basics (IaC, State File, Remote Backend & Modules)

**Interview Answer (Simple):**
**Terraform** is a declarative **Infrastructure as Code (IaC)** tool that provisions cloud resources (VPCs, EC2, RDS, AKS) across AWS, Azure, and GCP using HCL.
- **Core Workflow:** `terraform init` (download providers) -> `terraform plan` (preview changes) -> `terraform apply` (create/update) -> `terraform destroy`.
- **State File (`terraform.tfstate`):** Tracks real-world resource mappings. In teams, store it in a **remote backend** (e.g., S3 + DynamoDB locking, or Azure Blob) so two engineers don't corrupt state simultaneously.
- **Modules:** Reusable infrastructure blocks (e.g., a standard VPC or EKS module).

**Example:**
```hcl
resource "aws_s3_bucket" "uploads" {
  bucket = "my-app-uploads-prod"
}
```

**Hindi Summary:**
**Terraform** ek declarative IaC tool hai jo code se cloud resources (`init` -> `plan` -> `apply`) banata hai. `terraform.tfstate` file current infra track karti hai, jise team mein **remote backend** (S3/Azure Blob + state locking) mein rakhna zaroori hota hai.
