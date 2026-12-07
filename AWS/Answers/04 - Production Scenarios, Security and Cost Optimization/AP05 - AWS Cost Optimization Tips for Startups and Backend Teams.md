# AP05. AWS Cost Optimization Tips for Startups and Backend Teams

**Interview Answer (Simple):**
AWS bills usually spike due to idle compute, forgotten EBS/NAT Gateways, or unmonitored logs. The quickest wins are switching EC2/ECS/RDS to **Graviton (ARM)** instances (~20% cheaper and faster for Node.js), using **Compute Savings Plans / Reserved Instances** for baseline 24/7 workloads, and using **Spot Instances** for stateless workers/CI runners. Also set **S3 Lifecycle rules**, **CloudWatch Log retention**, and use **VPC Endpoints** for S3/DynamoDB to avoid expensive NAT Gateway data transfer fees.

**Key Points:**
- **Compute:** Use **Graviton (`t4g`, `c7g`)**, **Fargate Spot** for background workers, and **Savings Plans** for steady prod.
- **Networking Trap:** NAT Gateway charges ~$0.045/GB—add a **free S3/DynamoDB Gateway VPC Endpoint** so internal traffic never hits NAT.
- **Storage & Logs:** Delete unattached EBS volumes/old snapshots; set CloudWatch Log retention to 14–30 days; enable S3 Lifecycle to Glacier.
- **Non-Prod Environments:** Auto-stop dev/staging EC2 & RDS nights and weekends with EventBridge.

**Example:**
```text
Quickest 30-40% Bill Cut:
1. t3 -> t4g (Graviton) + 1-Yr Savings Plan
2. S3 Gateway VPC Endpoint (bypass NAT Gateway charges)
3. CloudWatch Log Retention = 30 days + S3 Lifecycle to Glacier
```

**Hindi Summary:**
AWS bill kam karne ke best tarike: Graviton (`t4g`) instances aur Savings Plans use karein, S3/DynamoDB ke liye free VPC Gateway Endpoint lagayein (NAT Gateway charges bachane ke liye), aur CloudWatch logs/S3 par retention & lifecycle rules set karein.
