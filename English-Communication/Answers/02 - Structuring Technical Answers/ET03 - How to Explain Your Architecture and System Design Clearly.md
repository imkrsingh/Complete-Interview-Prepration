# ET03. How to Explain Your Architecture and System Design Clearly

**Interview Answer (Simple):**
In System Design, jump from **Big Picture -> Request Flow -> Trade-offs**:
- **Start with Scope:** `"First, let me clarify if we're optimizing for low latency or strict consistency, and roughly how many daily users we expect."`
- **Narrate Left-to-Right:** `"The request hits our L7 Load Balancer, checks Redis cache first, then goes to our Node.js service and PostgreSQL."`
- **Explain Trade-offs Explicitly:** Senior engineers never say *"X is always best"*—say `"I chose PostgreSQL over MongoDB here because we need strict ACID transactions for payments."`

**Key Points:**
- **Use Signposting Words:** `"At a high level..."`, `"On the read path..."`, `"On the write path..."`, `"To handle bottlenecks..."`.
- **Always State One Trade-off:** Every choice (SQL vs NoSQL, Sync vs Async, Cache TTL) has a cost—mention it proactively!

**Example:**
```text
"On the write path, when a user uploads a PDF, the API returns 202 Accepted and pushes a job to BullMQ.
The trade-off is eventual consistency of 2–3 seconds, which we solve by showing a progress bar on the frontend."
```

**Hindi Summary:**
System Design explain karte waqt **Left-to-Right** (Client -> LB -> Cache -> Service -> DB/Queue) flow batayein, `"On the read path / write path"` jaise signposts use karein, aur har decision ka ek **trade-off** zaroor bolein.
