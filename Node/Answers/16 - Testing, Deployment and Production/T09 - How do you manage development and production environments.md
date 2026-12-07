# T9. How do you manage development and production environments?

**Interview Answer (Simple):**
I keep the codebase identical across all environments and move every difference — like database URLs, ports, API keys, and CORS origins — into environment variables. Locally, I load them from a `.env` file using `dotenv` and commit only a safe `.env.example` template to Git. In production, secrets are injected securely by the cloud platform or Secrets Manager. At startup, I validate all required environment variables using Zod or Joi so the app fails immediately if anything is missing.

**Key Points:**
- Keep code identical across environments; switch behavior using `NODE_ENV` and env vars.
- Keep `.env` in `.gitignore` and commit `.env.example` with dummy placeholder keys.
- Validate required env vars on startup with Zod or Joi so missing config fails fast.
- Show detailed error stacks in development, but hide stack traces and log JSON in production.
- Use `secure: true` cookies over HTTPS and strict CORS allowlists in production.

**Example:**
```js
if (process.env.NODE_ENV !== 'production') require('dotenv').config();
const env = z.object({
  PORT: z.coerce.number().default(3000),
  MONGO_URI: z.string().min(1),
  JWT_SECRET: z.string().min(32),
}).parse(process.env);
```

**Hindi Summary:**
Dev aur production manage karne ke liye code same rakhte hain aur saari settings environment variables mein rakhte hain.
Local par `.env` file (`dotenv`) use karte hain, Git mein sirf `.env.example` rakhte hain, aur production mein cloud platform ya Secrets Manager se keys dete hain.
Startup par Zod se env vars validate karte hain taaki koi key missing ho to app turant bata de.
