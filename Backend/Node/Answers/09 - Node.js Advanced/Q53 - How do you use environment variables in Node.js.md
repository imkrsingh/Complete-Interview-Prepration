# Q53. How do you use environment variables in Node.js?

**Interview Answer (Simple):**
First, you create a `.env` file with your settings like `PORT` and `MONGO_URI`, and add `.env` to `.gitignore`. Then, at the very top of your main entry file, you load it using `require('dotenv').config()`—or run Node 20+ with `--env-file=.env`. After that, you access any value anywhere in your app using `process.env.KEY_NAME`. It is also good practice to check at startup that required variables exist so the app fails early if one is missing.

**Key Points:**
- Load `dotenv` (`require('dotenv').config()` or `import 'dotenv/config'`) on line 1 of `server.js`.
- Or use Node 20+'s built-in flag: `node --env-file=.env server.js` (no package needed).
- Validate required variables at startup so missing secrets are caught immediately.
- In production (Docker, Render, AWS), set variables in the hosting dashboard instead of uploading `.env`.

**Example:**
```js
require('dotenv').config(); // Load .env on line 1

if (!process.env.MONGO_URI) throw new Error('MONGO_URI is required');

const PORT = Number(process.env.PORT) || 3000;
app.listen(PORT, () => console.log(`Server running on ${PORT}`));
```

**Hindi Summary:**
Sabse pehle `.env` file banakar `.gitignore` mein daalein, phir `server.js` ki pehli line par `require('dotenv').config()` lagayein (ya `node --env-file=.env` use karein).
Uske baad app mein kahin bhi `process.env.KEY` se value padh sakte hain aur startup par check kar sakte hain ki zaroori keys missing toh nahi hain.
Production mein `.env` upload karne ke bajaye hosting platform ki settings se env vars set karte hain.
