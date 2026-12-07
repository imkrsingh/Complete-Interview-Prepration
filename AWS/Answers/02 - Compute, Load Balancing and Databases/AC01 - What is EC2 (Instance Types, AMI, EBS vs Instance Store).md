# AC01. What is EC2 (Instance Types, AMI, EBS vs Instance Store)

**Interview Answer (Simple):**
Amazon EC2 (Elastic Compute Cloud) provides resizable virtual servers in the cloud where you can run your Node.js apps, Docker containers, or background workers. You launch an EC2 instance from an **AMI (Amazon Machine Image)**, which is a template containing the OS and pre-installed software. For storage, **EBS (Elastic Block Store)** is persistent network storage (survives stop/start), whereas **Instance Store** is temporary physical disk storage that loses data if the instance stops.

**Key Points:**
- **Instance Families:** `t3/t4g` (burstable/general web apps), `c6i` (CPU-heavy), `r6i` (memory-heavy like Redis), `g5` (GPU).
- **AMI:** Golden image with OS + Node.js + Docker pre-baked for fast Auto Scaling.
- **EBS:** Persistent SSD (`gp3`), supports snapshots and resizing; attached to one AZ.
- **User Data:** Startup script that runs once when EC2 boots (e.g., install Docker, start app).

**Example:**
```bash
# Example EC2 User Data script
#!/bin/bash
apt-get update -y
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt-get install -y nodejs
```

**Hindi Summary:**
EC2 cloud par virtual server deta hai. Ise launch karne ke liye AMI (OS template) use hota hai. Persistent data ke liye EBS volume use karte hain jo server stop hone par bhi data safe rakhta hai, jabki Instance Store temporary hota hai.
