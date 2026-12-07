# RP2. Difference between Redis Pub-Sub and Redis Streams

**Interview Answer (Simple):**
Redis Pub/Sub is fire-and-forget: messages aren't stored, every subscriber gets every message, and offline consumers miss them. Redis Streams (`XADD` / `XREADGROUP`) is an append-only log that persists messages, supports consumer groups for load-balancing work across workers, and tracks acknowledgments (`XACK`) so messages aren't lost on crashes.

**Key Points:**
- **Persistence:** Pub/Sub drops messages once sent; Streams store them in memory/disk until trimmed.
- **Delivery:** Pub/Sub broadcasts to all subscribers; Streams with Consumer Groups split work among workers.
- **Acknowledgments:** Streams track pending messages and require `XACK` after processing.
- **Replayability:** Consumers can read past messages in a Stream by ID, unlike Pub/Sub.

**Example:**
```redis
# Producer adds event to stream
XADD orders * orderId "101" status "created"
# Consumer group reads & acknowledges
XGROUP CREATE orders workers 0 MKSTREAM
XREADGROUP GROUP workers w1 COUNT 1 STREAMS orders >
XACK orders workers 1710000000000-0
```

**Hindi Summary:**
Pub/Sub fire-and-forget hai—message store nahi hota aur offline hone par miss ho jata hai.
Redis Streams messages ko persist karta hai, consumer groups se workers me kaam baantta hai aur `XACK` se reliable delivery deta hai.
