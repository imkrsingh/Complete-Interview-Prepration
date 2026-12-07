# AW03. What is VPC (Subnets, Route Tables, Internet Gateway and NAT)

**Interview Answer (Simple):**
A VPC (Virtual Private Cloud) is your own isolated private network inside AWS where you launch servers and databases. You split a VPC into **Public Subnets** (for Load Balancers, with a route to an **Internet Gateway**) and **Private Subnets** (for Node.js backend servers and RDS databases, hidden from the internet). When a server in a Private Subnet needs to call an external API or install npm updates without being publicly reachable, it goes out through a **NAT Gateway**.

**Key Points:**
- **Public Subnet:** Has a Route Table entry `0.0.0.0/0 -> Internet Gateway (IGW)` and public IPs.
- **Private Subnet:** No direct inbound internet access; safer for backend APIs and databases.
- **NAT Gateway:** Sits in a Public Subnet and lets Private Subnet instances make **outbound** internet calls only.
- **VPC Peering / PrivateLink:** Connects two VPCs privately without going over the public internet.

**Example:**
```text
Internet <--> [IGW] <--> Public Subnet (ALB, NAT Gateway)
                              │
                              ▼
                        Private Subnet (Node.js EC2/ECS, RDS)
```

**Hindi Summary:**
VPC aapka apna private cloud network hai. Load Balancer Public Subnet mein rehta hai (Internet Gateway se connected), jabki Backend aur Database Private Subnet mein rehte hain aur outbound internet ke liye NAT Gateway use karte hain.
