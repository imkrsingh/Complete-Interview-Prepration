# P9. How do you identify memory leaks?

**Interview Answer (Simple):**
In a healthy Node.js app, memory goes up during traffic and drops back down after garbage collection. If memory keeps climbing steadily and never drops back down, that signals a memory leak. To find the exact cause, I run the app with `node --inspect`, open Chrome DevTools Memory tab, and take two or three heap snapshots while sending traffic. Comparing those snapshots shows which objects keep growing and what code is still holding onto them.

**Key Points:**
- Watch `process.memoryUsage()` (`rss` and `heapUsed`): a steady upward climb means a leak.
- Take 2–3 heap snapshots in Chrome DevTools (`node --inspect`) under load and compare them.
- Use `clinic heapprofiler` or `v8.writeHeapSnapshot()` to inspect memory growth safely.
- Common culprits: unbounded global arrays/caches, unremoved event listeners, and uncleared timers.
- Increasing `--max-old-space-size` only delays the crash; it does not fix the leak.

**Example:**
```js
setInterval(() => {
  const mb = (process.memoryUsage().heapUsed / 1024 / 1024).toFixed(1);
  console.log(`Heap Used: ${mb} MB`);
}, 10000);
```

**Hindi Summary:**
Memory leak check karne ke liye `process.memoryUsage()` se `heapUsed` track karo — agar memory barhti ja rahi hai aur garbage collection ke baad neeche nahi aati, to leak hai.
`node --inspect` aur Chrome DevTools mein load ke dauran 2–3 heap snapshots lekar compare karo ki kaunse objects free nahi ho rahe.
Common galtiyan hain: unlimited global cache, listeners ya `setInterval` clear na karna, aur unclosed streams.
