# AW01. What is AWS, Regions, Availability Zones and Edge Locations

**Interview Answer (Simple):**
AWS (Amazon Web Services) is a cloud platform that provides on-demand servers, storage, databases, and networking over the internet. A **Region** is a physical geographic area (like `ap-south-1` Mumbai), and inside each Region are multiple isolated **Availability Zones (AZs)**—separate data centers with independent power and networking for high availability. **Edge Locations** are smaller cache servers around the world used by CloudFront and Route 53 to serve content fast to nearby users.

**Key Points:**
- **Region:** Geographic location (e.g., `us-east-1`, `ap-south-1`) chosen for low latency, compliance, and cost.
- **Availability Zone (AZ):** 1 or more isolated data centers inside a Region, connected via low-latency fiber.
- **High Availability:** Always deploy production apps and databases across at least **2 AZs**.
- **Edge Location:** CDN points of presence (PoPs) used by CloudFront to cache static/dynamic responses close to users.

**Example:**
```text
Region: ap-south-1 (Mumbai)
├── AZ-1a (EC2 + RDS Primary)
├── AZ-1b (EC2 + RDS Standby)
└── Edge Locations (Delhi, Bangalore, Mumbai) -> CloudFront Cache
```

**Hindi Summary:**
Region ek geographic area hota hai (jaise Mumbai), aur uske andar alag-alag isolated data centers hote hain jinhe Availability Zones (AZ) kehte hain. Edge Locations CDN cache servers hote hain jo users ke paas se fast content serve karte hain.
