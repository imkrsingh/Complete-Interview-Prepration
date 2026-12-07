# AM04. How to Store Secrets Safely (Secrets Manager vs Parameter Store)

**Interview Answer (Simple):**
Never commit `.env` files or API keys to Git or bake them into Docker images. In AWS, use **Secrets Manager** or **SSM Parameter Store** (with KMS encryption) to store DB passwords, JWT secrets, and Stripe keys. **Secrets Manager** is paid ($0.40/secret/month) and supports **automatic credential rotation** for RDS/databases, whereas **Parameter Store** is **free** for standard parameters and great for general config and encrypted `SecureString` secrets that don't need auto-rotation.

**Key Points:**
- **Never hardcode** secrets in `Dockerfile`, `docker-compose.yml`, or GitHub repos.
- **Secrets Manager:** Best for RDS passwords (native auto-rotation every 30 days) and cross-account sharing.
- **SSM Parameter Store:** Free up to 10,000 standard parameters; supports `SecureString` with AWS KMS.
- **Runtime Injection:** ECS/Lambda can inject secrets directly as environment variables via IAM Role at startup.

**Example:**
```js
import { SecretsManagerClient, GetSecretValueCommand } from "@aws-sdk/client-secrets-manager";

const client = new SecretsManagerClient({ region: "ap-south-1" });
const res = await client.send(new GetSecretValueCommand({ SecretId: "prod/db-creds" }));
const creds = JSON.parse(res.SecretString);
```

**Hindi Summary:**
`.env` ya API keys ko kabhi Git ya Docker image mein nahi daalte. RDS passwords ke liye Secrets Manager best hai (kyunki auto-rotation deta hai), aur normal encrypted config/secrets ke liye SSM Parameter Store free aur best option hai.
