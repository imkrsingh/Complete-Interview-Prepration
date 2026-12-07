# Q51. What is process.env?

**Interview Answer (Simple):**
`process.env` is a built-in global object in Node.js that holds all your environment variables as key-value pairs. It lets your code read settings like the server `PORT`, database URL, or API keys from the system or a `.env` file instead of hardcoding them. Every value inside `process.env` is always stored as a string. Because `process` is global, you can read `process.env` anywhere in your app without importing anything.

**Key Points:**
- Stores runtime config and secrets (`PORT`, `NODE_ENV`, `MONGO_URI`, `JWT_SECRET`).
- Values are **always strings**, so convert numbers or booleans (`Number(process.env.PORT)`).
- Returns `undefined` if a variable is missing, so always set a fallback or throw an error.
- Keeps the same code working across development, testing, and production.

**Example:**
```js
const PORT = Number(process.env.PORT) || 3000;
const MONGO_URI = process.env.MONGO_URI;

if (!MONGO_URI) throw new Error('MONGO_URI is missing');
```

**Hindi Summary:**
`process.env` Node.js ka ek global object hai jisme environment variables key-value pair ke roop mein rehte hain.
Iski madad se hum `PORT`, database URI, aur secret keys bina code mein hardcode kiye padh sakte hain.
Isme saari values hamesha string hoti hain, aur missing hone par fallback ya error lagana chahiye.
