# DF2. Difference between Docker Image and Container

**Interview Answer (Simple):**
A Docker Image is a read-only blueprint or template that contains the app code, runtime, and instructions to run the app. A Docker Container is a live, running instance created from that image. Just like a class and an object in OOP, you can create and run multiple containers from a single image.

**Key Points:**
- Image is static, read-only, and stored on disk.
- Container is a running process with its own writable layer.
- One image can be used to start many isolated containers.
- Images are built using `docker build`; containers are started with `docker run`.

**Example:**
```bash
# List downloaded/built images
docker images

# Create and start a container from an image
docker run -d --name api-1 node:20-alpine

# List running containers
docker ps
```

**Hindi Summary:**
Docker Image ek read-only blueprint ya template hota hai jisme app aur uska setup hota hai.
Container us image ka ek running instance hota hai, bilkul class aur object ki tarah.
Ek hi image se aap multiple containers chala sakte hain.
