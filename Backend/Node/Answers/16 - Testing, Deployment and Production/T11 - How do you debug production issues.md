# T11. How do you debug production issues?

**Interview Answer (Simple):**
In production, you never pause a live server with breakpoints because it blocks real users. Instead, I check monitoring dashboards first to see if it is a 5xx error spike, slow database query, high CPU, or rising memory. Then I take the `requestId` from the error and search our centralized logs and error tracker like Sentry to see the exact stack trace and request details. Once I find the root cause, I reproduce the bug safely in staging or locally, write a test for it, and deploy the fix.

**Key Points:**
- Start with metrics and alerts (5xx spikes, p95 latency, CPU %, or rising RAM).
- Trace the failing request using `requestId` in centralized logs and Sentry stack traces.
- Use DB `.explain()` for slow queries, CPU profilers for 100% CPU, and heap snapshots for leaks.
- Never restart a crashing server before collecting logs or snapshots, or you lose the evidence.
- Never expose `node --inspect` publicly in production; reproduce and fix in staging/local.

**Example:**
```js
const v8 = require('v8');
process.on('SIGUSR2', () => {
  logger.warn({ file: v8.writeHeapSnapshot() }, 'Heap snapshot saved');
});
```

**Hindi Summary:**
Production mein breakpoints nahi lagate — pehle dashboards par error spike, latency ya memory check karte hain.
Phir `requestId` ki help se centralized logs aur Sentry mein exact error aur stack trace dekhte hain.
Root cause milne par bug ko local ya staging par reproduce karke test ke saath fix karte hain.
