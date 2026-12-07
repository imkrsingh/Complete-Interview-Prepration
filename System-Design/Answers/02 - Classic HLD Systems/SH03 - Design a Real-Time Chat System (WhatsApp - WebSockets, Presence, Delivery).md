# SH03. Design a Real-Time Chat System (WhatsApp - WebSockets, Presence, Delivery)

**Interview Answer (Simple):**
A real-time chat system like **WhatsApp** needs persistent bidirectional connections, so we use **WebSockets** instead of HTTP polling.
1. **Connection & Routing:** Each user connects to a **Chat Gateway (WebSocket Server)**, which registers `userId -> serverId` in **Redis**. When Alice sends a message to Bob, Alice's server looks up Bob's server in Redis and forwards the message via **Redis Pub/Sub / Kafka**.
2. **Offline & Delivery Receipts:** If Bob is offline, the message is stored in an inbox/DB and sent via **APNs/FCM Push Notification**; `Sent (✓)`, `Delivered (✓✓)`, and `Read (blue ✓✓)` are tracked via ack events.
3. **Storage:** Store messages in **Cassandra / ScyllaDB / sharded MongoDB** partitioned by `(chatId, messageId/timestamp)` for fast write throughput and chronological reads.

**Key Points:**
- **Group Chats:** For small groups (<500), fan out to each member's queue; for huge channels, receivers pull.
- **Online Presence ("Last Seen"):** Client sends lightweight heartbeats every 15–30s to Redis with a TTL (`EX 45`); if TTL expires, user is offline.
- **Media:** Never send images/videos through WebSockets—upload directly to S3 via Presigned URL and send only the media URL in the chat message.

**Example:**
```text
Alice -> WS Server A -> Persist DB + Lookup Bob in Redis (Server B)
                     -> Pub/Sub/Kafka -> WS Server B -> Bob (Online)
                                      -> Push Notification (if Offline)
```

**Hindi Summary:**
WhatsApp jaisi chat ke liye **WebSockets** use karte hain aur `userId -> serverId` mapping **Redis** mein rakhte hain. Messages Cassandra/MongoDB mein save hote hain, media S3 Presigned URL se jaata hai, aur presence TTL heartbeats se track hoti hai.
