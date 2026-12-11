# P4. What is Clustering in Node.js?

**Interview Answer (Simple):**
Normally, a single Node.js process runs on only one CPU core, leaving the other cores unused. Clustering lets you run multiple copies of your Node.js app — called workers — on the same port, usually one worker per CPU core. A primary process manages these workers, shares incoming traffic among them, and restarts any worker that crashes. In production, we usually use PM2 cluster mode instead of writing raw cluster code.

**Key Points:**
- One Node process uses only 1 CPU core; clustering uses all available cores.
- A primary process spawns workers and distributes incoming requests across them.
- Workers do not share RAM, so store sessions and caches in Redis instead of local memory.
- In production, `pm2 start app.js -i max` handles clustering and zero-downtime reloads.
- Use Cluster to scale HTTP servers; use Worker Threads for single heavy CPU tasks.

**Example:**
```bash
pm2 start app.js -i max
pm2 reload app
```

**Hindi Summary:**
Ek Node.js process sirf 1 CPU core use karta hai, isliye multi-core server par baaki cores khali rehte hain.
Clustering se ek hi port par multiple worker processes chalte hain (har core ke liye ek) aur crash hone par auto-restart hote hain.
Production mein PM2 (`-i max`) use hota hai, aur workers memory share nahi karte isliye sessions Redis mein rakhte hain.
