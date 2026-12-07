# MT3. Read Concern and Write Concern (majority, w 1)

**Interview Answer (Simple):**
Write concern controls how many replica set members must acknowledge a write before MongoDB returns success to the client. `w: 1` means only the primary needs to confirm, which is fast, while `w: "majority"` waits for most nodes to save the data so it is safe from failover loss. Read concern controls what data a query can see, such as `"local"` for the node's latest data or `"majority"` to read only data safely replicated to most nodes.

**Key Points:**
- `w: 1` is faster but risks losing recent writes if the primary crashes before replication.
- `w: "majority"` ensures durability across most replica set nodes before acknowledging.
- `j: true` waits until the write is flushed to the on-disk journal.
- `readConcern: "majority"` prevents dirty reads of uncommitted or rolled-back data.

**Example:**
```js
await Order.create(
  [{ item: "Laptop", qty: 1 }],
  { writeConcern: { w: "majority", j: true } }
);
const orders = await Order.find({ item: "Laptop" }).readConcern("majority");
```

**Hindi Summary:**
Write concern batata hai ki write success bolne se pehle kitne nodes par data save hona chahiye — `w: 1` fast hai aur `w: "majority"` safe hai. Read concern decide karta hai ki query ko kaunsa data dikhega, jaise `"majority"` sirf wahi data padhta hai jo zyada tar nodes par replicate ho chuka ho.
