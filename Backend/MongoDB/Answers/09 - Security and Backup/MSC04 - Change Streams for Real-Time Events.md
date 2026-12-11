# MSC4. Change Streams for Real-Time Events

**Interview Answer (Simple):**
Change Streams let your Node.js application listen to real-time data changes (inserts, updates, deletes) in a collection, database, or entire cluster without polling. Under the hood, MongoDB reads the replica set oplog and pushes matching events over an open cursor. You can even pass an aggregation pipeline to filter specific events and save the event's `_id` resume token so your app can pick up where it left off after a restart.

**Key Points:**
- Requires a replica set or sharded cluster (does not work on a standalone `mongod`).
- Uses `$match` / `$project` pipelines to receive only relevant events (e.g., `operationType: "insert"`).
- Every event has a resume token (`_id`); pass `resumeAfter` on reconnect to avoid missing events.
- Ideal for sending notifications, syncing search indexes (Elasticsearch), or invalidating caches.

**Example:**
```js
const changeStream = Order.watch([{ $match: { operationType: "insert" } }]);
changeStream.on("change", (event) => {
  console.log("New order created:", event.fullDocument._id);
  // Save event._id as resumeToken for crash recovery
});
```

**Hindi Summary:**
Change Streams se aap bina baar-baar polling kiye MongoDB me hone wale real-time inserts, updates aur deletes ko listen kar sakte hain. Yeh internally replica set ke oplog par kaam karta hai aur har event ke saath ek resume token (`_id`) deta hai taaki app restart hone par bhi koi event miss na ho.
