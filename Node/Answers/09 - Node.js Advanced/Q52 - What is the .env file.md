# Q52. What is the .env file?

**Interview Answer (Simple):**
A `.env` file is a simple text file in the root of your project where you store secret keys and configuration values in `KEY=value` format. Instead of putting passwords, database links, or JWT secrets directly in your JavaScript code, you put them in `.env` and load them into `process.env`. We always add `.env` to `.gitignore` so secrets never get pushed to GitHub. To help teammates know which keys are needed, we commit a `.env.example` file with empty values.

**Key Points:**
- Plain `KEY=value` lines (no spaces around `=`, no semicolons needed).
- Never commit `.env` to Git; add it to `.gitignore` and share `.env.example` instead.
- Loaded using the `dotenv` package (`require('dotenv').config()`) or Node 20+ `--env-file=.env`.
- Mostly used for local development; in production, platforms (AWS, Render, Docker) inject env vars directly.

**Example:**
```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/myapp
JWT_SECRET=my-secret-key
```

**Hindi Summary:**
`.env` ek plain text file hoti hai jisme hum `KEY=value` format mein secrets aur config (jaise DB URI, API key) rakhte hain.
Isko `.gitignore` mein daalna zaroori hota hai taaki passwords GitHub par leak na hon, aur team ke liye `.env.example` share karte hain.
Local development mein `dotenv` ya `node --env-file=.env` se iski values `process.env` mein load hoti hain.
