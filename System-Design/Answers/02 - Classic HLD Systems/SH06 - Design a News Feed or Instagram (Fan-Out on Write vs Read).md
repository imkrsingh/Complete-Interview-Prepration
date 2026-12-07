# SH06. Design a News Feed or Instagram (Fan-Out on Write vs Read)

**Interview Answer (Simple):**
The core challenge in designing **Instagram / Twitter News Feed** is balancing fast reads with celebrity accounts:
- **Fan-Out on Write (Push Model):** When a normal user posts, background workers immediately push `postId` into every follower's pre-computed **Feed Cache** in Redis (`ZADD`). Reading the home feed is an instant `O(1)` Redis read!
- **Fan-Out on Read (Pull Model):** For **celebrities** with 50M+ followers, pushing to 50M Redis lists on every post would melt the system—so celebrity posts are fetched at read time and merged into the user's cached feed (**Hybrid Approach**).

**Key Points:**
- **Hybrid Model:** Push for regular users (< 10K followers); Pull & merge for celebrities.
- **Media Storage:** Photos/videos go to S3 + CDN; metadata (captions, likes, comments) in sharded DB/Redis.
- **Pagination:** Use **Cursor-based pagination** (`created_at < last_seen_ts`), never `OFFSET`, so new posts don't cause duplicate items while scrolling.

**Example:**
```text
Normal User posts -> Workers push postId to Followers' Redis Feed Lists
User opens Feed   -> Read Redis Feed List + Merge followed Celebrities' latest posts -> Hydrate from Cache/DB
```

**Hindi Summary:**
News Feed mein **Hybrid Fan-Out** use hota hai: normal users ke posts turant followers ke Redis feed cache mein push (**Fan-Out on Write**) hote hain, jabki celebrities ke posts read time par merge (**Fan-Out on Read**) hote hain.
