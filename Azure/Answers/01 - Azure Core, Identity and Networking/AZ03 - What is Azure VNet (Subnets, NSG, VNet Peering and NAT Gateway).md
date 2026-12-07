# AZ03. What is Azure VNet (Subnets, NSG, VNet Peering and NAT Gateway)

**Interview Answer (Simple):**
An **Azure Virtual Network (VNet)** is your private isolated network in Azure, divided into **Subnets** for different tiers (like Application Gateway, Backend Apps, and Private Endpoints for databases). A **Network Security Group (NSG)** acts as a stateful firewall attached to a Subnet or NIC to allow/deny traffic by IP, port, and protocol. For private backend apps that need a fixed outbound IP to call third-party APIs, you attach an **Azure NAT Gateway**, and to connect two VNets privately, you use **VNet Peering**.

**Key Points:**
- **NSG (Network Security Group):** Stateful firewall with priority-ordered `Allow`/`Deny` rules (lower number = higher priority).
- **Private Endpoints:** Gives Azure SQL, Redis, or Key Vault a private IP inside your VNet so they are completely unreachable from the public internet.
- **VNet Peering:** Connects two VNets over Microsoft's private backbone (even across regions).
- **NAT Gateway:** Provides predictable static outbound public IPs for private subnets.

**Example:**
```text
Internet -> Application Gateway (Subnet-Web)
              └──> App Service / AKS (Subnet-App, NSG allows only from Subnet-Web)
                     └──> Private Endpoint -> Azure SQL / Redis (Subnet-Data)
```

**Hindi Summary:**
Azure VNet aapka private network hai jo Subnets mein divide hota hai. NSG stateful firewall ki tarah ports/IPs control karta hai, Private Endpoint databases ko public internet se chhupata hai, aur NAT Gateway static outbound IP deta hai.
