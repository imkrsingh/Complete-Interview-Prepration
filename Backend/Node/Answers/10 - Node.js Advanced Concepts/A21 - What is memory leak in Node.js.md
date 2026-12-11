# A21. What is memory leak in Node.js?

**Interview Answer (Simple):**
A memory leak happens when objects your app no longer needs cannot be cleaned up by the Garbage Collector because some part of your code still holds a reference to them.
Because that unused memory never gets freed, RAM keeps climbing over time until the app slows down and crashes with an "out of memory" error.
The most common causes in Node.js are growing in-memory caches or arrays without a limit, forgotten `setInterval` timers, event listeners that are never removed, and unclosed database connections or streams.
You detect leaks by watching `process.memoryUsage()` over time and comparing heap snapshots in Chrome DevTools using `node --inspect`.

**Key Points:**
- Common causes: unbounded global caches/arrays, unremoved event listeners, forgotten timers, closures, unclosed sockets.
- Fix growing caches by setting size limits (`lru-cache`) or moving them to Redis with a TTL.
- Always clean up intervals (`clearInterval`) and listeners (`.off()` / `.once()`).
- Debug with `process.memoryUsage()`, `node --inspect` heap snapshots, or `v8.writeHeapSnapshot()`.

**Example:**
```js
const cache = {};
app.get('/data', (req, res) => {
  cache[req.query.id] = fetchBigData(); // Leak: grows forever without limit
  res.send('ok');
});
```

**Hindi Summary:**
Memory leak tab hota hai jab bekaar objects abhi bhi code mein referenced reh jaate hain aur Garbage Collector unhe free nahi kar pata.
Common reasons: bina limit ka cache ya array, band na kiye gaye `setInterval`, remove na kiye gaye listeners, aur unclosed connections.
`process.memoryUsage()` aur Chrome DevTools ke heap snapshots se leak pakadte hain, aur LRU cache ya Redis TTL se fix karte hain.
