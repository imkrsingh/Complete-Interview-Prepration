# Q5. What is the difference between dependencies and devDependencies?

**Interview Answer (Simple):**
Both are sections inside `package.json` that list packages our project installs, but they are used at different stages.
`dependencies` are packages our app actually needs to run in production for live users, such as Express or Mongoose.
`devDependencies` are helper tools we only use while building, formatting, or testing the code locally, like Nodemon, ESLint, or Jest.

**Key Points:**
- `npm install express` adds a package to `dependencies` (needed at runtime).
- `npm install -D nodemon` adds a package to `devDependencies` (needed only during development).
- Production deployments can skip dev tools with `npm install --omit=dev` to save space and time.
- Shipping fewer packages to production also reduces security exposure.

**Example:**
```bash
npm install express        # saved under "dependencies"
npm install -D nodemon     # saved under "devDependencies"
```

**Hindi Summary:**
`dependencies` wo packages hain jo live production server par app chalane ke liye zaroori hote hain, jaise Express ya Mongoose.
`devDependencies` sirf coding aur testing ke time kaam aate hain, jaise Nodemon ya Jest, aur production deploy mein skip kiye ja sakte hain.
