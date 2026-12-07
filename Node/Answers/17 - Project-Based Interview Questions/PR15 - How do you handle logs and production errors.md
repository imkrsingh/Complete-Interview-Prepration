# PR15. How do you handle logs and production errors?

**Interview Answer (Simple):**
In my project, we never use `console.log` in production; instead, we use Pino for fast structured JSON logging.
We attach a unique `requestId` to every incoming request so we can trace its full journey across logs, and we redact sensitive fields like passwords and tokens.
Expected 4xx errors are logged as warnings, while unexpected 5xx crashes are logged with full stack traces and sent to Sentry for instant alerts.
We also handle `unhandledRejection` and `uncaughtException` to log the crash and exit gracefully so PM2 or Docker restarts cleanly.

**Key Points:**
- **Structured JSON Logs:** Use Pino or Winston so tools like CloudWatch or Datadog can filter logs easily.
- **Correlation ID (`requestId`):** Include `requestId` in logs and responses to debug user issues fast.
- **Data Redaction:** Never log passwords, JWTs, cookies, or payment details.
- **Error Alerting:** Forward unexpected 5xx bugs to Sentry and return a safe message to clients.
- **Crash Recovery:** Listen to process crash events and exit cleanly for automatic restart.

**Hindi Summary:**
Production mein `console.log` ki jagah Pino se JSON format mein logs likhte hain aur password/token jaise fields redact karte hain.
Har request ko ek unique `requestId` milta hai taaki poora flow trace ho sake, aur 5xx errors Sentry par alert ke liye bheje jaate hain.
Client ko sirf safe message plus `requestId` dikhate hain, aur unexpected crash par app cleanly restart hota hai.
