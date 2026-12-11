# RC6. Building Leaderboards with Redis Sorted Sets (ZADD, ZREVRANGE)

**Interview Answer (Simple):**
Redis Sorted Sets (`ZSet`) are purpose-built for real-time leaderboards because they keep members automatically sorted by a numeric score in O(log N) time. We use `ZADD` or `ZINCRBY` to update a player's score, `ZREVRANGE` to fetch the top N players, and `ZREVRANK` to find any player's exact rank instantly.

**Key Points:**
- **Auto-sorted:** No expensive SQL `ORDER BY` queries needed on every request.
- **`ZINCRBY`:** Atomically adds points to a player's existing score.
- **`ZREVRANGE ... WITHSCORES`:** Returns top players from highest score to lowest.
- **`ZREVRANK`:** Gets a specific user's 0-based rank in O(log N) time.

**Example:**
```js
await redis.zadd('leaderboard', 150, 'alice', 220, 'bob');
await redis.zincrby('leaderboard', 50, 'alice'); // alice -> 200

const top3 = await redis.zrevrange('leaderboard', 0, 2, 'WITHSCORES');
const bobRank = await redis.zrevrank('leaderboard', 'bob'); // 0 (1st place)
```

**Hindi Summary:**
Real-time leaderboard ke liye Redis Sorted Set best hai kyunki ye scores ke hisaab se data ko automatically sort rakhta hai.
`ZADD`/`ZINCRBY` se score update hota hai, `ZREVRANGE` se top players milte hain aur `ZREVRANK` se kisi user ki rank turant milti hai.
