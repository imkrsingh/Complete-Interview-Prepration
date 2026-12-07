# AM03. What is CloudWatch (Logs, Metrics, Alarms) and X-Ray

**Interview Answer (Simple):**
**Amazon CloudWatch** is AWS's central monitoring tool for **Logs** (stdout/stderr from Lambda, ECS, EC2), **Metrics** (CPU, memory, ALB 5xx count, RDS connections), and **Alarms** (notify Slack/PagerDuty via SNS or trigger Auto Scaling when thresholds break). **AWS X-Ray** is a distributed tracing service that tracks a single request end-to-end across API Gateway, Node.js microservices, DynamoDB, and RDS so you can pinpoint exactly which call caused high latency.

**Key Points:**
- **CloudWatch Logs Insights:** SQL-like query language to search JSON logs (e.g., find all `status >= 500` in the last hour).
- **Log Retention:** Set retention (e.g., 14 or 30 days) instead of "Never Expire" to avoid huge CloudWatch bills.
- **CloudWatch Alarms:** Alert on ALB `HTTPCode_Target_5XX_Count`, RDS CPU > 80%, or SQS DLQ > 0.
- **X-Ray:** Builds a service map showing latency breakdown per microservice and DB query.

**Example:**
```text
fields @timestamp, @message
| filter level = "error" and statusCode >= 500
| sort @timestamp desc
| limit 20
```

**Hindi Summary:**
CloudWatch aapke AWS apps ke Logs, Metrics aur Alarms ek jagah rakhta hai (aur Auto Scaling trigger karta hai). X-Ray distributed tracing tool hai jo batata hai ki ek request mein kaunsi microservice ya DB query slow chal rahi hai.
