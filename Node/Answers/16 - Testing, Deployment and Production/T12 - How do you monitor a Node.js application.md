# T12. How do you monitor a Node.js application?

**Interview Answer (Simple):**
Monitoring means continuously watching how healthy, fast, and stable your Node.js app is in real time. I track four main things: runtime metrics like CPU, memory, and event loop lag; API metrics like request rate, error rate, and p95/p99 latency; structured logs; and error tracking with tools like Sentry. I also expose `/health` and `/ready` endpoints so uptime tools and load balancers can verify that the app and database are working. Whenever errors spike or latency rises, alerts go straight to Slack or PagerDuty.

**Key Points:**
- Track Node-specific **event loop lag**, heap memory, and process restarts (`pm2 monit`).
- Watch API **RED** metrics: Request rate, Error rate (5xx %), and Duration (p95/p99 latency).
- Expose `/health` (app alive) and `/ready` (DB connected) endpoints for load balancers.
- Use Prometheus + Grafana (`prom-client`) for metrics, and Sentry or Datadog for errors/APM.
- Set automated Slack or PagerDuty alerts for downtime, slow responses, or error spikes.

**Example:**
```js
app.get('/ready', (req, res) => {
  const dbUp = mongoose.connection.readyState === 1;
  res.status(dbUp ? 200 : 503).json({ status: dbUp ? 'ready' : 'not_ready' });
});
```

**Hindi Summary:**
Monitoring ka matlab live app ki health, speed aur errors ko lagatar track karna hai.
Isme hum event loop lag, memory, p95 latency aur 5xx error rate dekhte hain (`prom-client` + Grafana, PM2, Sentry ya Datadog se).
Saath hi `/health` aur `/ready` endpoints par alerts lagate hain taaki koi problem aate hi Slack ya PagerDuty par notification mil jaaye.
