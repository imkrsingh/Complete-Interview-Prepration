# DP1. Passing Environment Variables Safely in Docker

**Interview Answer (Simple):**
Never hardcode secrets like API keys or database passwords in a Dockerfile using `ENV` or `COPY .env`, because anyone who pulls the image can read them in image history. Instead, pass environment variables at runtime using `docker run -e`, `--env-file .env`, or `env_file` in Docker Compose. In production (like Kubernetes or ECS), inject secrets using secret managers or orchestrator secrets.

**Key Points:**
- Never bake `.env` files or secrets into the Docker image (ignore `.env` in `.dockerignore`).
- Pass config at runtime using `-e KEY=VALUE` or `--env-file .env`.
- In `docker-compose.yml`, use `env_file: .env` or `environment:`.
- Use secret managers (AWS Secrets Manager, Docker Secrets, K8s Secrets) in production.

**Example:**
```bash
# Pass single env var at runtime
docker run -d -e PORT=3000 -e NODE_ENV=production my-app

# Pass an entire .env file at runtime
docker run -d --env-file .env -p 3000:3000 my-app
```

**Hindi Summary:**
Dockerfile ke andar kabhi bhi `.env` copy ya passwords hardcode nahi karne chahiye, kyunki image history se koi bhi unhe dekh sakta hai.
Secrets aur config hamesha container chalate waqt `-e` ya `--env-file` se runtime pe pass karein.
Production mein AWS Secrets Manager ya Kubernetes Secrets use karna best rehta hai.
