# SS01. Design an E-Commerce Flash Sale and Inventory Locking System

**Interview Answer (Simple):**
In a Flash Sale (100 iPhones, 100,000 concurrent buyers), naive `SELECT stock -> UPDATE stock` causes **overselling** (stock goes negative) and DB deadlocks.
1. **Virtual Queue / Rate Limiting:** Put a Waiting Room / Rate Limiter at the edge so only manageable traffic enters checkout.
2. **Atomic Inventory Hold:** Decrement stock atomically in **Redis** (`DECRBY` / Lua script returning error if `< 0`) OR use a single atomic SQL update: `UPDATE products SET stock = stock - 1 WHERE id = $1 AND stock > 0 RETURNING stock`.
3. **TTL Reservation:** Hold inventory in Redis for 10 minutes while the user pays; if payment succeeds, persist order in DB; if timeout/fail, release stock back.

**Key Points:**
- **Never read-then-write in JS memory** (`if (product.stock > 0) product.stock--`)—that guarantees race conditions.
- **Optimistic vs Pessimistic Locking:** Atomic conditional `UPDATE ... WHERE stock >= qty` is lock-free and faster than `SELECT ... FOR UPDATE` at extreme contention.
- **Hot Row Contention:** Split 1,000 units of a hot SKU across 10 sub-buckets in Redis/DB to spread write locks.

**Example:**
```sql
-- Atomic conditional update (zero overselling!)
UPDATE inventory
SET available = available - 1, reserved = reserved + 1
WHERE product_id = $1 AND available >= 1
RETURNING available;
```

**Hindi Summary:**
Flash Sale mein overselling rokne ke liye kabhi JS mein check-then-update na karein. **Redis atomic Lua script** ya SQL conditional `UPDATE ... WHERE available >= 1` use karein, aur payment timeout par reservation release karein.
