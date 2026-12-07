# BS01. API Suddenly Became Very Slow in Production - How Do You Debug?

**Interview Answer (Simple):**
First, I check logs, CPU, RAM, and APM metrics to see if the problem is on one server or everywhere. Next, I check if a slow database query, missing index, or a slow third-party API is blocking the request. Then I look at recent deployments or traffic spikes to find what changed. If needed, I add caching, fix the slow query, or roll back the bad release to restore speed quickly.

**Key Points:**
- Check APM, server CPU/RAM, and error logs first.
- Look for slow DB queries (`EXPLAIN`) or missing indexes.
- Check external API timeouts and connection pool limits.
- Roll back recent bad code or add quick caching/rate limits.

**Example:**
```js
const start = Date.now();
const data = await db.query("SELECT * FROM orders WHERE user_id = $1", [userId]);
const ms = Date.now() - start;
if (ms > 500) console.warn(`Slow query (${ms}ms) for user ${userId}`);
```

**Hindi Summary:**
Pehle logs, CPU/RAM aur APM dashboard check karte hain ki problem DB, third-party API ya server pe hai.
Slow query milne par index add karte hain, timeout lagate hain, ya recent buggy deploy rollback kar dete hain.
