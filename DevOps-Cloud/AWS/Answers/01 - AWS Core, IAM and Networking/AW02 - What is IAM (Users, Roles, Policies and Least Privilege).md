# AW02. What is IAM (Users, Roles, Policies and Least Privilege)

**Interview Answer (Simple):**
IAM (Identity and Access Management) controls **who** can access **which** AWS resources and **what actions** they can perform. Instead of hardcoding access keys inside your Node.js app, you attach an **IAM Role** to your EC2 instance, ECS task, or Lambda function so it gets temporary, automatically rotated credentials. Always follow the **Principle of Least Privilege**—give only the exact permissions needed, nothing more.

**Key Points:**
- **IAM User:** Long-term identity for a person (enable MFA, avoid using Root user).
- **IAM Group:** Collection of users sharing the same permissions (e.g., `Developers`, `Admins`).
- **IAM Role:** Temporary identity assumed by AWS services (EC2, Lambda, ECS) — no hardcoded `.env` keys needed.
- **IAM Policy:** JSON document defining `Effect` (`Allow`/`Deny`), `Action` (`s3:PutObject`), and `Resource`.

**Example:**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:PutObject", "s3:GetObject"],
    "Resource": "arn:aws:s3:::my-app-uploads/*"
  }]
}
```

**Hindi Summary:**
IAM decide karta hai ki kaun kya access kar sakta hai. Production mein server par access keys hardcode karne ke bajay IAM Role attach karna chahiye, aur hamesha Least Privilege (sirf zaroori permissions) follow karna chahiye.
