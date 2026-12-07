# PR11. How do you deploy your project?

**Interview Answer (Simple):**
In my project, we containerize our Node.js app with Docker and automate testing and deployment using GitHub Actions.
Whenever we push to `main`, CI runs our lint and Jest tests, builds the Docker image, and deploys it to our cloud server.
In production, Nginx handles HTTPS and forwards traffic to our app, while secrets are injected through environment variables and validated at startup.
We also expose a `/health` check endpoint and handle `SIGTERM` graceful shutdowns so deployments do not drop active requests.

**Key Points:**
- **CI/CD Pipeline:** Run tests before building and deploying with GitHub Actions.
- **Env Validation:** Check all required env vars at boot so the app fails fast if anything is missing.
- **Reverse Proxy:** Put Nginx in front for SSL/HTTPS termination and enable `trust proxy`.
- **Zero-Downtime:** Use `/health` readiness checks plus `SIGTERM` graceful shutdowns (or PM2 reload).

**Example:**
```text
git push main -> GitHub Actions (lint + tests)
  -> Build Docker image & deploy
  -> Nginx (HTTPS) -> Node containers / PM2 cluster
  -> /health check + SIGTERM graceful shutdown
```

**Hindi Summary:**
Code push hone par GitHub Actions pehle tests run karta hai, phir Docker image build karke cloud par deploy karta hai.
Production mein Nginx HTTPS sambhalta hai, secrets environment variables se aate hain aur startup par validate hote hain.
Zero-downtime deployment ke liye `/health` check aur `SIGTERM` graceful shutdown use karte hain.
