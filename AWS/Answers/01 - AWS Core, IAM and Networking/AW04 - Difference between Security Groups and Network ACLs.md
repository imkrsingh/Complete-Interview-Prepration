# AW04. Difference between Security Groups and Network ACLs

**Interview Answer (Simple):**
Both Security Groups (SGs) and Network ACLs (NACLs) act as firewalls in a VPC, but at different levels. A **Security Group** works at the **instance/resource level** and is **stateful**—if you allow inbound traffic on port 443, the response traffic is automatically allowed out. A **Network ACL** works at the **subnet level**, is **stateless** (you must explicitly allow both inbound and outbound rules), and supports explicit `Deny` rules (useful for blocking malicious IPs).

**Key Points:**
- **Security Group:** Instance-level, **stateful**, supports `Allow` rules only, rules evaluated together.
- **Network ACL:** Subnet-level, **stateless**, supports both `Allow` and `Deny` rules, evaluated by rule number order.
- **Best Practice:** Chain Security Groups—e.g., RDS Security Group allows port `5432` **only from** the Backend Security Group ID, not an open IP range.

**Example:**
```text
ALB SG (allows 443 from 0.0.0.0/0)
  └──> Node App SG (allows 3000 ONLY from ALB SG)
         └──> RDS SG (allows 5432 ONLY from Node App SG)
```

**Hindi Summary:**
Security Group instance level par lagta hai aur stateful hota hai (sirf Allow rules). Network ACL subnet level par lagta hai aur stateless hota hai (Allow aur Deny dono rules support karta hai, jaise kisi attacker IP ko block karna).
