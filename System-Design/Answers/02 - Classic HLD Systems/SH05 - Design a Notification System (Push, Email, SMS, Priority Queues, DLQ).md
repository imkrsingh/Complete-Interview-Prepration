# SH05. Design a Notification System (Push, Email, SMS, Priority Queues, DLQ)

**Interview Answer (Simple):**
A scalable Notification System sends millions of **Push (FCM/APNs)**, **Email (SES/SendGrid)**, and **SMS (Twilio)** alerts without slowing down core APIs. Producers publish a notification event to a **Notification Service**, which checks user **preferences & rate limits** (don't spam users at 3 AM), renders the template, and routes the job into **channel-specific queues** (separate Kafka/SQS/BullMQ queues for OTPs vs Marketing). Dedicated **Workers** call third-party providers with **exponential backoff** retries and a **DLQ** for failures.

**Key Points:**
- **Priority Separation (Critical!):** Always isolate **High-Priority** queues (OTPs, payment alerts) from **Bulk/Low-Priority** queues (marketing promos) so 1 million promo emails never delay an OTP!
- **Idempotency / Deduplication:** Track `notificationId` in Redis so retries never send the same OTP/email twice.
- **Multi-Provider Fallback:** If Twilio fails for SMS, automatically fail over to AWS SNS / Vonage.

**Example:**
```text
Event -> Notification Service (Prefs + Rate Limit)
           ├── High Priority Queue (OTP)  -> SMS/Email Workers -> Twilio / SES
           └── Bulk Queue (Promos)        -> Push Workers      -> FCM / APNs (+ DLQ)
```

**Hindi Summary:**
Notification System mein **High-Priority (OTP)** aur **Bulk (Marketing)** queues ko alag rakhte hain taaki OTP delay na ho. Deduplication ke liye Redis idempotency, retries ke liye exponential backoff + DLQ, aur multi-provider fallback lagate hain.
