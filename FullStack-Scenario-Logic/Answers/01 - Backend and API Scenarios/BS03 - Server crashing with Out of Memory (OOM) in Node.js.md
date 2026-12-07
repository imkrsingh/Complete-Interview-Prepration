# BS03. Server Crashing with Out of Memory (OOM) in Node.js

**Interview Answer (Simple):**
First, I check the crash logs and memory graphs to see if memory grows slowly over time (memory leak) or spikes suddenly on one big request. Next, I take a heap snapshot in staging or production and inspect it in Chrome DevTools to find objects that are not being garbage collected. Common causes are global arrays, unclosed timers, event listeners, or loading huge files/DB results into RAM at once. I fix the leak, use streams or pagination for large data, and set `--max-old-space-size` properly.

**Key Points:**
- Monitor `process.memoryUsage()` and look for steady RSS/heap growth.
- Take heap snapshots (`v8.writeHeapSnapshot()`) to find retained objects.
- Watch out for global caches without TTL, unclosed listeners, and big payloads.
- Use streams and DB pagination instead of loading everything into memory.

**Example:**
```js
// Bad: loads 100k rows into RAM
const users = await User.findAll();

// Good: process in small batches
for await (const batch of fetchUsersInBatches(500)) {
  await processBatch(batch);
}
```

**Hindi Summary:**
Memory dheere-dheere badh rahi hai toh memory leak hai, ya ek bade request pe spike ho raha hai.
Heap snapshot se leaked objects pakadte hain aur bade data ke liye pagination ya streams use karte hain.
