# AM02. What is EventBridge and Dead Letter Queue (DLQ)

**Interview Answer (Simple):**
**Amazon EventBridge** is a serverless event bus used to route events between AWS services, SaaS apps, and your own microservices using JSON content rules, and it also replaces legacy cron jobs with **EventBridge Scheduler**. A **Dead Letter Queue (DLQ)** is a separate fallback queue where failed messages are sent after exceeding `maxReceiveCount` retries in SQS or Lambda—preventing bad messages ("poison pills") from blocking your main queue forever.

**Key Points:**
- **EventBridge vs SNS:** EventBridge supports rich JSON content filtering, schema registry, and 100+ SaaS/AWS targets; SNS is simpler and faster for raw fan-out.
- **DLQ Purpose:** Isolates failing messages so you can inspect logs, fix the bug, and **redrive** them back to the main queue.
- **CloudWatch Alarm on DLQ:** Always alert on `ApproximateNumberOfMessagesVisible > 0` in your DLQ.

**Example:**
```text
Main SQS Queue (maxReceiveCount = 3)
  └── Fails 3 times ──> Dead Letter Queue (DLQ) ──> CloudWatch Alarm -> Slack
```

**Hindi Summary:**
EventBridge ek smart event router aur cron scheduler hai jo JSON rules ke base par events route karta hai. Dead Letter Queue (DLQ) ek fallback queue hoti hai jahan baar-baar fail hone wale messages bhej diye jaate hain taaki main queue block na ho.
