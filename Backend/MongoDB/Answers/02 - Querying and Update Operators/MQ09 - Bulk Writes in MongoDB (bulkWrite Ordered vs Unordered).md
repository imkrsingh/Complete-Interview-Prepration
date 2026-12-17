# MQ9. Bulk Writes in MongoDB (bulkWrite Ordered vs Unordered)

**Interview Answer (Simple):**
`bulkWrite()` lets us send multiple write operations (`insertOne`, `updateOne`, `updateMany`, `deleteOne`, `deleteMany`, `replaceOne`) in a single network round-trip to MongoDB. It significantly improves throughput compared to running individual queries in a loop, and supports `ordered: true` (default) or `ordered: false`.

**Key Points:**
- **`ordered: true` (Default):** Executes operations sequentially in order. If one operation fails (e.g., duplicate key `11000`), MongoDB **stops** and skips all remaining operations.
- **`ordered: false`:** Executes operations in parallel/unordered manner. If one fails, MongoDB **continues** executing the rest and reports all errors at the end—much faster for large batches.
- **Batch Size Limit:** A single `bulkWrite` batch can hold up to **100,000** operations (and total BSON payload must stay under **16MB** / 48MB driver wire limit, though drivers auto-split batches in modern versions).
- **Use Cases:** Syncing external feeds, bulk inventory updates, CSV imports, and batch status updates.

**Example:**
```javascript
await db.collection("orders").bulkWrite(
  [
    { insertOne: { document: { _id: 101, status: "paid", total: 500 } } },
    {
      updateOne: {
        filter: { _id: 102 },
        update: { $set: { status: "shipped" } },
        upsert: true
      }
    },
    { deleteOne: { filter: { status: "expired" } } }
  ],
  { ordered: false }
);
```

**Hindi Summary:**
`bulkWrite()` se hum ek hi network call mein multiple `insert`, `update`, aur `delete` operations bhej sakte hain, jisse performance bahut fast hoti hai. `ordered: true` mein ek error aane par aage ke operations ruk jaate hain, jabki `ordered: false` mein baaki operations parallel mein chalte rehte hain.
