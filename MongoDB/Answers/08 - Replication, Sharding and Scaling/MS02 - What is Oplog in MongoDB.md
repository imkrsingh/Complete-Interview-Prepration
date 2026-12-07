# MS2. What is Oplog in MongoDB

**Interview Answer (Simple):**
The oplog (operations log) is a special capped collection named `oplog.rs` inside the `local` database of every replica set member. It records every write operation (insert, update, delete) that changes data on the primary in an idempotent format. Secondary nodes continuously tail the primary's oplog and replay those operations on their own data to stay in sync.

**Key Points:**
- Stored in `local.oplog.rs` as a capped (fixed-size) collection that overwrites oldest entries when full.
- Operations are idempotent, meaning applying the same entry twice produces the exact same result.
- Also powers Change Streams and point-in-time recovery backups.
- If a secondary falls behind and the primary's oplog overwrites needed entries, the secondary must do a full initial sync.

**Example:**
```js
// Inspect the latest 5 oplog entries in mongosh
use local
db.oplog.rs.find().sort({ $natural: -1 }).limit(5);
```

**Hindi Summary:**
Oplog (`local.oplog.rs`) ek special capped collection hoti hai jo primary par hone wale har write operation ko record karti hai. Secondary nodes lagatar primary ke oplog ko read karke wahi operations apne upar replay karte hain taaki data sync me rahe; Change Streams bhi isi par kaam karte hain.
