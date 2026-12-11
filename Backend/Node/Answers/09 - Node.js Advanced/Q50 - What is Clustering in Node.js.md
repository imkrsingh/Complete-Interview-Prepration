# Q50. What is Clustering in Node.js?

**Interview Answer (Simple):**
Node.js runs JavaScript on a single thread, which means one Node process only uses one CPU core even if your server has 8 cores. Clustering solves this by running multiple copies of your Node app—called workers—that all share the same port. A primary process creates and manages these workers, and automatically restarts any worker that crashes. In production, tools like PM2 handle clustering for us with a single command.

**Key Points:**
- **Uses all CPU cores:** Forks one worker process per CPU core (`os.cpus().length`).
- **Shared port:** Incoming requests are distributed across workers by the primary process/OS.
- **No shared memory:** Each worker has its own memory, so store sessions in Redis instead of RAM.
- **Production tool:** `pm2 start app.js -i max` enables cluster mode without boilerplate code.

**Example:**
```js
const cluster = require('cluster');
const os = require('os');

if (cluster.isPrimary) {
  for (let i = 0; i < os.cpus().length; i++) cluster.fork();
} else {
  app.listen(3000);
}
```

**Hindi Summary:**
Node.js single-threaded hai isliye ek process sirf ek CPU core use karta hai; Clustering se hum har CPU core par ek worker process chala sakte hain.
Saare workers ek hi port share karte hain aur primary process unhe manage aur crash hone par restart karta hai.
Production mein log `pm2 start app.js -i max` use karte hain, aur memory share na hone ki wajah se sessions Redis mein rakhte hain.
