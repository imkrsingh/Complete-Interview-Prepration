# GQ05. The N+1 Query Problem in GraphQL & How DataLoader Solves It

**Interview Answer (Simple):**
- **N+1 Problem:** When fetching `N` users (`1` query: `SELECT * FROM users`) and each user's `posts` resolver runs a separate query (`SELECT * FROM posts WHERE user_id = ?`), it triggers `1 + N` database queries!
- **Solution — DataLoader:** Created per request in `context`, **DataLoader** solves N+1 in two ways:
  1. **Batching:** Collects all individual `.load(userId)` calls within a single event loop tick and executes **one** batched query (`WHERE user_id IN (1, 2, 3...)`).
  2. **Per-Request Caching:** Deduplicates repeated `.load(id)` calls for the same ID within the same request.

**Example:**
```js
import DataLoader from "dataloader";

// Created per request in GraphQL context
const postLoader = new DataLoader(async (userIds) => {
  const posts = await db.posts.findByUserIds(userIds);
  return userIds.map((id) => posts.filter((p) => p.userId === id));
});
```

**Hindi Summary:**
GraphQL mein **N+1 problem** tab aati hai jab `N` parent items ke liye nested resolver `N` alag DB queries chala deta hai (`1 + N` queries). **DataLoader** ek hi tick ki saari IDs ko **batch** karke single `IN (...)` query chalata hai aur per-request caching karta hai.
