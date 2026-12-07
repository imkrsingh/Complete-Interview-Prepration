# BS10. Zero-Downtime Deployment and Graceful Shutdown on SIGTERM

**Interview Answer (Simple):**
During a deployment, Kubernetes or PM2 sends a `SIGTERM` signal before killing the old server. In my app, I listen for `SIGTERM`, stop accepting new HTTP requests, and let in-flight requests finish cleanly. At the same time, my `/health` endpoint returns unhealthy so the Load Balancer stops routing new traffic to the old instance. Once active requests finish, I close database and Redis connections and exit with code 0, while new instances are already serving traffic.

**Key Points:**
- Run at least 2 instances behind a Load Balancer with a `/health` check.
- Listen to `SIGTERM` and call `server.close()` to stop new connections.
- Wait for active requests to finish, then close DB/Redis pools cleanly.
- Set a force-exit timeout (e.g., 15–30s) so stuck requests don't hang forever.

**Example:**
```js
process.on("SIGTERM", () => {
  server.close(async () => {
    await db.end();
    await redis.quit();
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 15000);
});
```

**Hindi Summary:**
Deploy ke waqt `SIGTERM` aane par `server.close()` se naye requests band karte hain aur chal rahe requests complete hone dete hain.
Phir DB aur Redis close karke exit karte hain, jabki Load Balancer naye instances par traffic bhej deta hai — zero downtime!
