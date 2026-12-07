# AP06. Common AWS Interview Scenarios for Node.js Developers

**Interview Answer (Simple):**
Interviewers often ask practical Node.js + AWS architecture questions rather than pure definitions. For example: if a **Lambda function times out** calling an external API, check if it's in a Private Subnet without a **NAT Gateway**; if **RDS hits "too many connections"** from Lambda, add **RDS Proxy**; if **ECS tasks keep restarting**, check CloudWatch logs for OOM (`Exit Code 137`) or failing ALB health checks (`/health` returning 500 or taking too long).

**Key Points:**
- **Lambda hangs in VPC:** Needs a Private Subnet + NAT Gateway (or VPC Endpoint) to reach S3/external APIs.
- **Lambda + PostgreSQL connection spike:** Use **RDS Proxy** (or DynamoDB) instead of opening 1,000 raw `pg` pools.
- **ECS Task `Exit Code 137`:** Container hit memory limit (`OOMKilled`)—increase task memory or fix memory leak.
- **Slow file upload API:** Never buffer 50MB files in Express/Multer—use **S3 Presigned URLs** directly from the frontend.

**Example:**
```text
Symptom -> Root Cause -> Fix
- Lambda timeout in VPC       -> No NAT Gateway         -> Add NAT / VPC Endpoint
- RDS max_connections error   -> Lambda/Cluster burst   -> Add RDS Proxy
- ECS Exit Code 137           -> Memory limit exceeded  -> Increase RAM / fix leak
- ALB 502 on Node.js          -> keepAliveTimeout < 60s -> Set keepAliveTimeout = 65s
```

**Hindi Summary:**
Node.js + AWS ke classic scenarios: VPC Lambda hang ho toh NAT Gateway check karein, RDS connections full ho toh RDS Proxy lagayein, ECS Exit Code 137 matlab OOM memory issue, aur ALB 502 matlab Node `keepAliveTimeout` 60s se kam hai.
