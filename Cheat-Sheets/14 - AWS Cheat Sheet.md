# ⚡ AWS — Complete Cheat Sheet (24 Q&As)

> Every single question from **AWS** with its concise interview answer, Hindi recall, and direct link to the full file.

## 01 - AWS Core, IAM and Networking

### 1. [AW01. What is AWS, Regions, Availability Zones and Edge Locations](../DevOps-Cloud/AWS/Answers/01%20-%20AWS%20Core%2C%20IAM%20and%20Networking/AW01%20-%20What%20is%20AWS%2C%20Regions%2C%20Availability%20Zones%20and%20Edge%20Locations.md)
AWS (Amazon Web Services) is a cloud platform that provides on-demand servers, storage, databases, and networking over the internet. A **Region** is a physical geographic area (like `ap-south-1` Mumbai), and inside each Region are multiple isolated **Availability Zones (AZs)**—separate data centers with independent power and networking for high availability. **Edge Locations** are smaller cache servers around the world used by CloudFront and Route 53 to serve content fast to nearby users.

**Hindi Recall:** Region ek geographic area hota hai (jaise Mumbai), aur uske andar alag-alag isolated data centers hote hain jinhe Availability Zones (AZ) kehte hain. Edge Locations CDN cache servers hote hain jo users ke paas se fast content serve karte hain.

### 2. [AW02. What is IAM (Users, Roles, Policies and Least Privilege)](../DevOps-Cloud/AWS/Answers/01%20-%20AWS%20Core%2C%20IAM%20and%20Networking/AW02%20-%20What%20is%20IAM%20(Users%2C%20Roles%2C%20Policies%20and%20Least%20Privilege).md)
IAM (Identity and Access Management) controls **who** can access **which** AWS resources and **what actions** they can perform. Instead of hardcoding access keys inside your Node.js app, you attach an **IAM Role** to your EC2 instance, ECS task, or Lambda function so it gets temporary, automatically rotated credentials. Always follow the **Principle of Least Privilege**—give only the exact permissions needed, nothing more.

**Hindi Recall:** IAM decide karta hai ki kaun kya access kar sakta hai. Production mein server par access keys hardcode karne ke bajay IAM Role attach karna chahiye, aur hamesha Least Privilege (sirf zaroori permissions) follow karna chahiye.

### 3. [AW03. What is VPC (Subnets, Route Tables, Internet Gateway and NAT)](../DevOps-Cloud/AWS/Answers/01%20-%20AWS%20Core%2C%20IAM%20and%20Networking/AW03%20-%20What%20is%20VPC%20(Subnets%2C%20Route%20Tables%2C%20Internet%20Gateway%20and%20NAT).md)
A VPC (Virtual Private Cloud) is your own isolated private network inside AWS where you launch servers and databases. You split a VPC into **Public Subnets** (for Load Balancers, with a route to an **Internet Gateway**) and **Private Subnets** (for Node.js backend servers and RDS databases, hidden from the internet). When a server in a Private Subnet needs to call an external API or install npm updates without being publicly reachable, it goes out through a **NAT Gateway**.

**Hindi Recall:** VPC aapka apna private cloud network hai. Load Balancer Public Subnet mein rehta hai (Internet Gateway se connected), jabki Backend aur Database Private Subnet mein rehte hain aur outbound internet ke liye NAT Gateway use karte hain.

### 4. [AW04. Difference between Security Groups and Network ACLs](../DevOps-Cloud/AWS/Answers/01%20-%20AWS%20Core%2C%20IAM%20and%20Networking/AW04%20-%20Difference%20between%20Security%20Groups%20and%20Network%20ACLs.md)
Both Security Groups (SGs) and Network ACLs (NACLs) act as firewalls in a VPC, but at different levels. A **Security Group** works at the **instance/resource level** and is **stateful**—if you allow inbound traffic on port 443, the response traffic is automatically allowed out. A **Network ACL** works at the **subnet level**, is **stateless** (you must explicitly allow both inbound and outbound rules), and supports explicit `Deny` rules (useful for blocking malicious IPs).

**Hindi Recall:** Security Group instance level par lagta hai aur stateful hota hai (sirf Allow rules). Network ACL subnet level par lagta hai aur stateless hota hai (Allow aur Deny dono rules support karta hai, jaise kisi attacker IP ko block karna).

### 5. [AW05. What is S3 (Buckets, Storage Classes, Presigned URLs and Lifecycle)](../DevOps-Cloud/AWS/Answers/01%20-%20AWS%20Core%2C%20IAM%20and%20Networking/AW05%20-%20What%20is%20S3%20(Buckets%2C%20Storage%20Classes%2C%20Presigned%20URLs%20and%20Lifecycle).md)
Amazon S3 (Simple Storage Service) is an infinitely scalable object storage service used for storing files like images, videos, backups, and static frontend builds. You organize files inside **Buckets** using unique keys. To save costs, you can use **Lifecycle Rules** to automatically move old files to cheaper **Storage Classes** like S3 Standard-IA or Glacier. For secure uploads/downloads without making the bucket public, your Node.js server generates short-lived **Presigned URLs**.

**Hindi Recall:** S3 ek scalable object storage hai files, images aur backups store karne ke liye. Purani files ko saste storage classes (Glacier) mein bhejne ke liye Lifecycle Rules lagate hain, aur secure direct uploads ke liye Presigned URLs use karte hain.

### 6. [AW06. What is CloudFront (CDN) and Route 53 (DNS)](../DevOps-Cloud/AWS/Answers/01%20-%20AWS%20Core%2C%20IAM%20and%20Networking/AW06%20-%20What%20is%20CloudFront%20(CDN)%20and%20Route%2053%20(DNS).md)
**Route 53** is AWS's managed DNS service that translates your domain name (like `api.myapp.com`) into an IP address or AWS resource (like an ALB or CloudFront distribution), and also supports health checks and failover routing. **CloudFront** is AWS's global Content Delivery Network (CDN) that caches static files (React builds, S3 images) and even API responses at Edge Locations close to users, reducing latency and protecting your origin server with HTTPS and AWS WAF.

**Hindi Recall:** Route 53 ek DNS service hai jo domain ko server/ALB se map karti hai. CloudFront ek CDN hai jo Edge Locations par files cache karke website ko fast banata hai aur private S3 buckets ko securely serve karta hai.

## 02 - Compute, Load Balancing and Databases

### 7. [AC01. What is EC2 (Instance Types, AMI, EBS vs Instance Store)](../DevOps-Cloud/AWS/Answers/02%20-%20Compute%2C%20Load%20Balancing%20and%20Databases/AC01%20-%20What%20is%20EC2%20(Instance%20Types%2C%20AMI%2C%20EBS%20vs%20Instance%20Store).md)
Amazon EC2 (Elastic Compute Cloud) provides resizable virtual servers in the cloud where you can run your Node.js apps, Docker containers, or background workers. You launch an EC2 instance from an **AMI (Amazon Machine Image)**, which is a template containing the OS and pre-installed software. For storage, **EBS (Elastic Block Store)** is persistent network storage (survives stop/start), whereas **Instance Store** is temporary physical disk storage that loses data if the instance stops.

**Hindi Recall:** EC2 cloud par virtual server deta hai. Ise launch karne ke liye AMI (OS template) use hota hai. Persistent data ke liye EBS volume use karte hain jo server stop hone par bhi data safe rakhta hai, jabki Instance Store temporary hota hai.

### 8. [AC02. What is ALB vs NLB (Load Balancing) and Auto Scaling](../DevOps-Cloud/AWS/Answers/02%20-%20Compute%2C%20Load%20Balancing%20and%20Databases/AC02%20-%20What%20is%20ALB%20vs%20NLB%20(Load%20Balancing)%20and%20Auto%20Scaling.md)
An **Application Load Balancer (ALB)** operates at **Layer 7 (HTTP/HTTPS)** and can route traffic based on URL paths (`/api/*`, `/auth/*`), hostnames, or headers, and handles SSL termination. A **Network Load Balancer (NLB)** operates at **Layer 4 (TCP/UDP)** for ultra-low latency, static IPs, and millions of requests per second. **Auto Scaling Groups (ASG)** automatically add or remove EC2 instances based on metrics like CPU usage or ALB request count per target, and replace unhealthy instances automatically.

**Hindi Recall:** ALB Layer 7 (HTTP/HTTPS) par kaam karta hai aur URL path ke hisaab se routing + SSL termination karta hai. NLB Layer 4 (TCP) par ultra-fast traffic ke liye hota hai. Auto Scaling load badhne par naye servers automatically add aur kam hone par remove kar deta hai.

### 9. [AC03. What is AWS Lambda and Serverless Architecture (Cold Starts)](../DevOps-Cloud/AWS/Answers/02%20-%20Compute%2C%20Load%20Balancing%20and%20Databases/AC03%20-%20What%20is%20AWS%20Lambda%20and%20Serverless%20Architecture%20(Cold%20Starts).md)
AWS Lambda is a serverless compute service where you upload your Node.js function and AWS runs it automatically in response to events—without managing any servers. You pay only for the exact milliseconds your code runs, and it scales automatically from 0 to thousands of concurrent requests. A **Cold Start** happens when AWS spins up a new execution environment for an idle function, adding ~100ms–1s of startup latency (higher if the Lambda is inside a VPC or has a huge bundle).

**Hindi Recall:** Lambda serverless hai—bina server manage kiye code run hota hai aur sirf execution time ka bill aata hai. Cold Start tab hota hai jab idle Lambda pehli baar start hota hai; ise kam karne ke liye bundle chhota rakhte hain aur DB connections handler ke bahar reuse karte hain.

### 10. [AC04. What is API Gateway and how it works with Lambda or EC2](../DevOps-Cloud/AWS/Answers/02%20-%20Compute%2C%20Load%20Balancing%20and%20Databases/AC04%20-%20What%20is%20API%20Gateway%20and%20how%20it%20works%20with%20Lambda%20or%20EC2.md)
Amazon API Gateway is a fully managed entry point ("front door") for your APIs that sits in front of Lambda, EC2, or ALB. It handles **authentication (JWT/Cognito/Lambda Authorizers)**, **rate limiting & throttling**, **request validation**, **CORS**, and **API versioning** before requests even reach your backend code. AWS offers **HTTP API** (faster, cheaper, best for Lambda/JWT) and **REST API** (feature-rich with request transformation, caching, and API keys).

**Hindi Recall:** API Gateway APIs ka front door hai jo authentication, rate limiting, CORS aur routing handle karta hai, phir request Lambda ya EC2/ALB ko forward karta hai. Dhyaan rakhein ki iska max timeout 29 seconds hota hai.

### 11. [AC05. What is RDS (Multi-AZ vs Read Replicas) vs DynamoDB](../DevOps-Cloud/AWS/Answers/02%20-%20Compute%2C%20Load%20Balancing%20and%20Databases/AC05%20-%20What%20is%20RDS%20(Multi-AZ%20vs%20Read%20Replicas)%20vs%20DynamoDB.md)
**Amazon RDS** is a managed relational database (PostgreSQL, MySQL) where AWS handles backups, patching, and failover. Inside RDS, **Multi-AZ** creates a synchronous standby copy in another AZ purely for **high availability & automatic failover**, whereas **Read Replicas** use asynchronous replication to **scale read-heavy traffic** (analytics, feeds). **DynamoDB** is a fully managed serverless NoSQL key-value/document database designed for single-digit millisecond latency at massive scale.

**Hindi Recall:** RDS managed SQL database hai: Multi-AZ failover/HA ke liye hota hai (standby par read nahi kar sakte), aur Read Replicas read traffic scale karne ke liye. DynamoDB serverless NoSQL hai jo massive scale par millisecond latency deta hai.

### 12. [AC06. What is ElastiCache (Redis) and ECS vs EKS](../DevOps-Cloud/AWS/Answers/02%20-%20Compute%2C%20Load%20Balancing%20and%20Databases/AC06%20-%20What%20is%20ElastiCache%20(Redis)%20and%20ECS%20vs%20EKS.md)
**Amazon ElastiCache** is a managed in-memory caching service supporting **Redis (Valkey)** and **Memcached**, used by Node.js apps for sub-millisecond caching, sessions, rate limiting, and BullMQ queues. For running Docker containers, **ECS (Elastic Container Service)** is AWS's simpler, native container orchestrator (especially with **Fargate** serverless mode), while **EKS (Elastic Kubernetes Service)** is managed Kubernetes—chosen when teams need cloud-agnostic K8s portability or complex multi-service workloads.

**Hindi Recall:** ElastiCache managed Redis deta hai fast caching aur sessions ke liye. Containers chalane ke liye ECS (especially Fargate) simple aur AWS-native hai, jabki EKS managed Kubernetes hai jo complex ya multi-cloud setups ke liye use hota hai.

## 03 - Messaging, CI-CD and Observability

### 13. [AM01. Difference between SQS and SNS (Queues vs Pub-Sub)](../DevOps-Cloud/AWS/Answers/03%20-%20Messaging%2C%20CI-CD%20and%20Observability/AM01%20-%20Difference%20between%20SQS%20and%20SNS%20(Queues%20vs%20Pub-Sub).md)
**SQS (Simple Queue Service)** is a **pull-based message queue** where a producer sends a job (like "send welcome email" or "generate invoice") and one worker polls and processes it—if the worker crashes, the message stays in the queue for retry. **SNS (Simple Notification Service)** is a **push-based Pub/Sub** service that broadcasts one event to multiple subscribers at the same time (e.g., Lambda, SQS queues, Email, SMS). In production, teams often combine them in the **SNS -> SQS Fan-Out** pattern.

**Hindi Recall:** SQS ek message queue hai (pull-based) jahan ek job ek worker pick karta hai—background jobs aur decoupling ke liye best. SNS ek Pub/Sub service hai (push-based) jo ek event ko ek saath multiple jagah broadcast karti hai. Dono ko mila kar Fan-Out pattern banta hai.

### 14. [AM02. What is EventBridge and Dead Letter Queue (DLQ)](../DevOps-Cloud/AWS/Answers/03%20-%20Messaging%2C%20CI-CD%20and%20Observability/AM02%20-%20What%20is%20EventBridge%20and%20Dead%20Letter%20Queue%20(DLQ).md)
**Amazon EventBridge** is a serverless event bus used to route events between AWS services, SaaS apps, and your own microservices using JSON content rules, and it also replaces legacy cron jobs with **EventBridge Scheduler**. A **Dead Letter Queue (DLQ)** is a separate fallback queue where failed messages are sent after exceeding `maxReceiveCount` retries in SQS or Lambda—preventing bad messages ("poison pills") from blocking your main queue forever.

**Hindi Recall:** EventBridge ek smart event router aur cron scheduler hai jo JSON rules ke base par events route karta hai. Dead Letter Queue (DLQ) ek fallback queue hoti hai jahan baar-baar fail hone wale messages bhej diye jaate hain taaki main queue block na ho.

### 15. [AM03. What is CloudWatch (Logs, Metrics, Alarms) and X-Ray](../DevOps-Cloud/AWS/Answers/03%20-%20Messaging%2C%20CI-CD%20and%20Observability/AM03%20-%20What%20is%20CloudWatch%20(Logs%2C%20Metrics%2C%20Alarms)%20and%20X-Ray.md)
**Amazon CloudWatch** is AWS's central monitoring tool for **Logs** (stdout/stderr from Lambda, ECS, EC2), **Metrics** (CPU, memory, ALB 5xx count, RDS connections), and **Alarms** (notify Slack/PagerDuty via SNS or trigger Auto Scaling when thresholds break). **AWS X-Ray** is a distributed tracing service that tracks a single request end-to-end across API Gateway, Node.js microservices, DynamoDB, and RDS so you can pinpoint exactly which call caused high latency.

**Hindi Recall:** CloudWatch aapke AWS apps ke Logs, Metrics aur Alarms ek jagah rakhta hai (aur Auto Scaling trigger karta hai). X-Ray distributed tracing tool hai jo batata hai ki ek request mein kaunsi microservice ya DB query slow chal rahi hai.

### 16. [AM04. How to Store Secrets Safely (Secrets Manager vs Parameter Store)](../DevOps-Cloud/AWS/Answers/03%20-%20Messaging%2C%20CI-CD%20and%20Observability/AM04%20-%20How%20to%20Store%20Secrets%20Safely%20(Secrets%20Manager%20vs%20Parameter%20Store).md)
Never commit `.env` files or API keys to Git or bake them into Docker images. In AWS, use **Secrets Manager** or **SSM Parameter Store** (with KMS encryption) to store DB passwords, JWT secrets, and Stripe keys. **Secrets Manager** is paid ($0.40/secret/month) and supports **automatic credential rotation** for RDS/databases, whereas **Parameter Store** is **free** for standard parameters and great for general config and encrypted `SecureString` secrets that don't need auto-rotation.

**Hindi Recall:** `.env` ya API keys ko kabhi Git ya Docker image mein nahi daalte. RDS passwords ke liye Secrets Manager best hai (kyunki auto-rotation deta hai), aur normal encrypted config/secrets ke liye SSM Parameter Store free aur best option hai.

### 17. [AM05. Deploying Node.js App on AWS (EC2 + PM2 + Nginx vs ECS + ECR)](../DevOps-Cloud/AWS/Answers/03%20-%20Messaging%2C%20CI-CD%20and%20Observability/AM05%20-%20Deploying%20Node.js%20App%20on%20AWS%20(EC2%20%2B%20PM2%20%2B%20Nginx%20vs%20ECS%20%2B%20ECR).md)
For a quick single-server setup, you can deploy Node.js on **EC2** using **PM2** (process manager for clustering and auto-restart) behind **Nginx** (reverse proxy + SSL via Certbot). For scalable production apps, the standard approach is containerizing the Node.js app with Docker, pushing the image to **ECR (Elastic Container Registry)**, and running it on **ECS Fargate** behind an **ALB**—which gives zero-downtime rolling deploys, auto-scaling, and no OS patching.

**Hindi Recall:** Chhote projects ke liye EC2 par PM2 + Nginx use karte hain. Scalable production Node.js apps ke liye Docker image ECR mein push karke ECS Fargate + ALB par chalana best rehta hai kyunki scaling aur zero-downtime deploys automatic milte hain.

### 18. [AM06. CI-CD on AWS (GitHub Actions to ECR-ECS or S3-CloudFront)](../DevOps-Cloud/AWS/Answers/03%20-%20Messaging%2C%20CI-CD%20and%20Observability/AM06%20-%20CI-CD%20on%20AWS%20(GitHub%20Actions%20to%20ECR-ECS%20or%20S3-CloudFront).md)
In a modern AWS CI/CD pipeline using **GitHub Actions**, pushing to `main` triggers tests and linting, then authenticates to AWS securely using **OIDC (OpenID Connect)**—so you don't even store long-lived AWS access keys in GitHub Secrets. For a **Node.js backend**, the workflow builds a Docker image, pushes it to **ECR**, and updates the **ECS** service. For a **React/Next.js frontend**, it runs `npm run build`, syncs `dist/` to **S3**, and invalidates the **CloudFront** cache.

**Hindi Recall:** GitHub Actions mein OIDC se bina static keys ke AWS IAM Role assume karte hain. Backend ke liye Docker image ECR mein push karke ECS update karte hain, aur Frontend ke liye build ko S3 par sync karke CloudFront cache invalidate karte hain.

## 04 - Production Scenarios, Security and Cost Optimization

### 19. [AP01. Debugging 502 Bad Gateway or 504 Timeout on ALB](../DevOps-Cloud/AWS/Answers/04%20-%20Production%20Scenarios%2C%20Security%20and%20Cost%20Optimization/AP01%20-%20Debugging%20502%20Bad%20Gateway%20or%20504%20Timeout%20on%20ALB.md)
A **502 Bad Gateway** on an ALB means the load balancer reached your Node.js target, but got an invalid or closed response—most commonly because Node.js crashed, returned malformed headers, or closed an idle keep-alive socket right as ALB sent a request. A **504 Gateway Timeout** means the ALB connected, but your Node.js app took longer than the ALB's **idle timeout** (default 60 seconds) to reply—usually due to a slow DB query, a blocked Event Loop, or a Security Group blocking the target port.

**Hindi Recall:** ALB par 502 tab aata hai jab Node.js crash ho jaye ya keep-alive socket ALB se pehle close kar de (isliye `keepAliveTimeout` 65s rakhte hain). 504 tab aata hai jab backend 60s ke andar response na de (slow DB query ya Security Group block).

### 20. [AP02. Securing S3 Buckets and Uploading Files via Presigned URLs](../DevOps-Cloud/AWS/Answers/04%20-%20Production%20Scenarios%2C%20Security%20and%20Cost%20Optimization/AP02%20-%20Securing%20S3%20Buckets%20and%20Uploading%20Files%20via%20Presigned%20URLs.md)
Never make an S3 bucket public-writable or route large file uploads through your Node.js server (which wastes RAM and bandwidth). Instead, enable **Block All Public Access** on S3, serve files through **CloudFront with OAC (Origin Access Control)**, and use **Presigned URLs** for uploads. When a user wants to upload a file, your Node.js API verifies auth, checks file type/size limits, generates a short-lived Presigned URL (e.g., 2 minutes), and the browser uploads directly to S3.

**Hindi Recall:** S3 bucket ko hamesha private rakhein (Block Public Access ON) aur files CloudFront OAC se serve karein. Uploads ke liye Node.js se file pass karne ke bajay short-lived Presigned URL generate karke browser se direct S3 par upload karwayein.

### 21. [AP03. Handling High Traffic Spikes in AWS (Auto Scaling, Caching, SQS)](../DevOps-Cloud/AWS/Answers/04%20-%20Production%20Scenarios%2C%20Security%20and%20Cost%20Optimization/AP03%20-%20Handling%20High%20Traffic%20Spikes%20in%20AWS%20(Auto%20Scaling%2C%20Caching%2C%20SQS).md)
To survive a 10x traffic spike (like a flash sale), you combine **caching at the edge**, **horizontal scaling**, and **async queuing**. First, put **CloudFront** in front to absorb static and cacheable traffic, and **WAF** to block bots. Second, cache hot DB reads in **ElastiCache Redis** so RDS doesn't get overwhelmed. Third, configure **ALB + Auto Scaling (ECS/EC2)** with pre-warmed minimum capacity, and push heavy tasks (emails, invoices, webhooks) into **SQS** so APIs stay fast.

**Hindi Recall:** Traffic spike handle karne ke liye 4 layers lagate hain: CloudFront + WAF (edge par), ElastiCache Redis + RDS Proxy (DB bachane ke liye), Auto Scaling (extra servers), aur SQS (heavy background jobs decouple karne ke liye).

### 22. [AP04. Zero-Downtime Deployment Strategies (Blue-Green and Rolling)](../DevOps-Cloud/AWS/Answers/04%20-%20Production%20Scenarios%2C%20Security%20and%20Cost%20Optimization/AP04%20-%20Zero-Downtime%20Deployment%20Strategies%20(Blue-Green%20and%20Rolling).md)
In a **Rolling Deployment** (default in ECS), AWS gradually replaces old containers/instances with new ones in batches—checking health checks before shifting traffic—so the app stays online throughout. In a **Blue-Green Deployment** (using CodeDeploy with ECS or Route 53 weighted DNS), you spin up a full **Green** environment running the new version alongside the live **Blue** environment, test it, and then switch 100% of ALB traffic instantaneously—allowing a 1-click rollback if anything breaks.

**Hindi Recall:** Rolling deployment mein purane servers/containers batch-by-batch naye se replace hote hain. Blue-Green mein poora naya (Green) environment ready karke ek saath traffic shift karte hain—jisse agar bug aaye toh turant Blue par rollback ho sakta hai.

### 23. [AP05. AWS Cost Optimization Tips for Startups and Backend Teams](../DevOps-Cloud/AWS/Answers/04%20-%20Production%20Scenarios%2C%20Security%20and%20Cost%20Optimization/AP05%20-%20AWS%20Cost%20Optimization%20Tips%20for%20Startups%20and%20Backend%20Teams.md)
AWS bills usually spike due to idle compute, forgotten EBS/NAT Gateways, or unmonitored logs. The quickest wins are switching EC2/ECS/RDS to **Graviton (ARM)** instances (~20% cheaper and faster for Node.js), using **Compute Savings Plans / Reserved Instances** for baseline 24/7 workloads, and using **Spot Instances** for stateless workers/CI runners. Also set **S3 Lifecycle rules**, **CloudWatch Log retention**, and use **VPC Endpoints** for S3/DynamoDB to avoid expensive NAT Gateway data transfer fees.

**Hindi Recall:** AWS bill kam karne ke best tarike: Graviton (`t4g`) instances aur Savings Plans use karein, S3/DynamoDB ke liye free VPC Gateway Endpoint lagayein (NAT Gateway charges bachane ke liye), aur CloudWatch logs/S3 par retention & lifecycle rules set karein.

### 24. [AP06. Common AWS Interview Scenarios for Node.js Developers](../DevOps-Cloud/AWS/Answers/04%20-%20Production%20Scenarios%2C%20Security%20and%20Cost%20Optimization/AP06%20-%20Common%20AWS%20Interview%20Scenarios%20for%20Node.js%20Developers.md)
Interviewers often ask practical Node.js + AWS architecture questions rather than pure definitions. For example: if a **Lambda function times out** calling an external API, check if it's in a Private Subnet without a **NAT Gateway**; if **RDS hits "too many connections"** from Lambda, add **RDS Proxy**; if **ECS tasks keep restarting**, check CloudWatch logs for OOM (`Exit Code 137`) or failing ALB health checks (`/health` returning 500 or taking too long).

**Hindi Recall:** Node.js + AWS ke classic scenarios: VPC Lambda hang ho toh NAT Gateway check karein, RDS connections full ho toh RDS Proxy lagayein, ECS Exit Code 137 matlab OOM memory issue, aur ALB 502 matlab Node `keepAliveTimeout` 60s se kam hai.

