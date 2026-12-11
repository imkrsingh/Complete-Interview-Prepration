# AP01. Debugging 502 or 504 Timeout on Azure App Service and Application Gateway

**Interview Answer (Simple):**
A **502 Bad Gateway** on Azure App Service or Application Gateway usually means your Node.js app crashed on startup, is listening on the wrong `PORT`, or closed a keep-alive TCP socket before the gateway did. A **504 Gateway Timeout** means the request reached your app, but took longer than the gateway timeout (230s on App Service, default 20–30s on Application Gateway)—most often due to slow DB queries, missing NSG/Private Endpoint access, or an Event Loop freeze.

**Key Points:**
- **App Service 502:** Check `Log Stream` / `Diagnose and solve problems`—common causes are `process.env.PORT` mismatch (`WEBSITES_PORT`), missing `node_modules`, or uncaught startup errors.
- **Keep-Alive Fix:** Set Node's `server.keepAliveTimeout` higher than Application Gateway's timeout (or > 65s) to avoid 502 socket race conditions.
- **230-Second Hard Limit (App Service):** Azure App Service load balancer drops any single HTTP request after 230 seconds—offload long exports/reports to **Service Bus + Worker**.
- **Application Gateway 502:** Check Backend Health probe (`/health` must return `200 OK`) and NSG rules.

**Example:**
```js
const port = process.env.PORT || 3000;
const server = app.listen(port, () => console.log(`Listening on ${port}`));
server.keepAliveTimeout = 65000;
server.headersTimeout = 66000;
```

**Hindi Summary:**
App Service par 502 aksar galat `PORT`, startup crash ya keep-alive socket mismatch se aata hai. 504 tab aata hai jab request gateway timeout (App Service par 230s) cross kar jaye—long jobs ko Service Bus par offload karein.
