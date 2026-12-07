# MT4. Read Preference (primary, secondaryPreferred)

**Interview Answer (Simple):**
Read preference tells the MongoDB driver which replica set member should handle read queries. The default is `primary`, which always reads from the primary node so you get the freshest data. Options like `secondaryPreferred` read from a secondary node when available and fall back to the primary if none are up, which helps offload heavy analytics or reporting queries.

**Key Points:**
- `primary` (default) guarantees strong consistency and the latest data.
- `primaryPreferred` reads from primary, falling back to secondary during failover.
- `secondary` / `secondaryPreferred` reduce load on the primary but may return slightly stale data.
- `nearest` picks the node with the lowest network latency, regardless of role.

**Example:**
```js
// Read heavy report from a secondary node to protect the primary
const report = await Order.find({ status: "completed" })
  .read("secondaryPreferred")
  .lean();
```

**Hindi Summary:**
Read preference driver ko batata hai ki read query kis node par bhejni hai. Default `primary` hota hai jo hamesha latest data deta hai, jabki `secondaryPreferred` reports ya heavy reads ko secondary par bhej kar primary ka load kam karta hai (thoda stale data chalega).
