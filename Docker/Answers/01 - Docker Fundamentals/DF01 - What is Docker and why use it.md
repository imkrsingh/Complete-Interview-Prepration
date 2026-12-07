# DF1. What is Docker and why use it

**Interview Answer (Simple):**
Docker is a tool that packages our application and all its dependencies into a portable container. It solves the "it works on my machine" problem because the app runs the exact same way on a laptop, testing server, or production cloud. Unlike heavy virtual machines, Docker containers share the host OS kernel, so they are lightweight and start in seconds.

**Key Points:**
- Packages code, runtime (like Node.js), and system libraries together.
- Guarantees the same behavior across dev, staging, and production.
- Lightweight and starts in seconds compared to Virtual Machines.
- Easy to share and deploy using registries like Docker Hub.

**Example:**
```bash
# Build an image from Dockerfile
docker build -t my-node-app .

# Run the container on port 3000
docker run -d -p 3000:3000 my-node-app
```

**Hindi Summary:**
Docker ek tool hai jo app aur uski saari dependencies ko ek container mein pack karta hai.
Isse "mere laptop pe chal raha hai" wali problem khatam ho jati hai kyunki har jagah environment same rehta hai.
Yeh bahut lightweight hota hai aur seconds mein start ho jata hai.
