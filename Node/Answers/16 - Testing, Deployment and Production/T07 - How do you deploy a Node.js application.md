# T7. How do you deploy a Node.js application?

**Interview Answer (Simple):**
To deploy a Node.js app to production, I set `NODE_ENV=production`, install only production packages with `npm ci --omit=dev`, and pass secrets via environment variables. I run the app using PM2 cluster mode or inside Docker containers so it uses all CPU cores and restarts automatically if it crashes. In front of Node, I put Nginx or a cloud load balancer to handle HTTPS and forward traffic safely. I also add a `/health` endpoint and handle `SIGTERM` for graceful shutdowns without dropping active requests.

**Key Points:**
- Set `NODE_ENV=production` and inject secrets via cloud env vars, never commit `.env` files.
- Run with PM2 cluster mode (`pm2 reload`) or Docker containers (AWS ECS, Cloud Run, EC2, Render).
- Put Nginx or a Load Balancer in front for HTTPS/SSL and set `app.set('trust proxy', 1)`.
- Expose a `/health` endpoint so load balancers know the server is ready.
- Handle `SIGTERM` to close the HTTP server and DB connections cleanly during deployments.

**Example:**
```js
app.get('/health', (req, res) => res.status(200).json({ status: 'ok' }));
process.on('SIGTERM', () => {
  server.close(() => mongoose.connection.close().then(() => process.exit(0)));
});
```

**Hindi Summary:**
Node.js app deploy karne ke liye `NODE_ENV=production` set karte hain aur PM2 cluster mode ya Docker se server run karte hain taaki crash hone par auto-restart ho.
Aage Nginx ya cloud load balancer lagate hain jo HTTPS handle karta hai aur traffic Node tak bhejta hai.
Zero-downtime deploy ke liye `/health` route aur `SIGTERM` graceful shutdown lagana zaroori hota hai.
