# DF5. What is .dockerignore and why is it important

**Interview Answer (Simple):**
A `.dockerignore` file works just like `.gitignore`—it tells Docker which files and folders to skip when sending the build context to the Docker daemon. For Node.js apps, ignoring `node_modules`, `.git`, and `.env` makes builds much faster and keeps images small. It also improves security by preventing secrets like `.env` files from accidentally getting baked into the image.

**Key Points:**
- Speeds up `docker build` by reducing the build context size.
- Prevents local `node_modules` from overwriting container dependencies.
- Keeps sensitive files like `.env` and `.git` out of the final image.
- Reduces final image size and avoids unnecessary cache invalidation.

**Example:**
```text
node_modules
npm-debug.log
.git
.env
dist
coverage
```

**Hindi Summary:**
`.dockerignore` bilkul `.gitignore` ki tarah kaam karta hai aur build ke time faltu files ko skip karta hai.
Isse `node_modules` aur `.env` jaisi files image ke andar copy nahi hoti.
Iska fayda yeh hai ki build fast hota hai, image chhoti banti hai, aur secrets safe rehte hain.
