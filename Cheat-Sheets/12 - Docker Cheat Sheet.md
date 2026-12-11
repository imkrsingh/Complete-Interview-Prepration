# ⚡ Docker — Complete Cheat Sheet (24 Q&As)

> Every single question from **Docker** with its concise interview answer, Hindi recall, and direct link to the full file.

## 01 - Docker Fundamentals

### 1. [DF1. What is Docker and why use it](../DevOps-Cloud/Docker/Answers/01%20-%20Docker%20Fundamentals/DF01%20-%20What%20is%20Docker%20and%20why%20use%20it.md)
Docker is a tool that packages our application and all its dependencies into a portable container. It solves the "it works on my machine" problem because the app runs the exact same way on a laptop, testing server, or production cloud. Unlike heavy virtual machines, Docker containers share the host OS kernel, so they are lightweight and start in seconds.

**Hindi Recall:** Docker ek tool hai jo app aur uski saari dependencies ko ek container mein pack karta hai.
Isse "mere laptop pe chal raha hai" wali problem khatam ho jati hai kyunki har jagah environment same rehta hai.
Yeh bahut lightweight hota hai aur seconds mein start ho jata hai.

### 2. [DF2. Difference between Docker Image and Container](../DevOps-Cloud/Docker/Answers/01%20-%20Docker%20Fundamentals/DF02%20-%20Difference%20between%20Docker%20Image%20and%20Container.md)
A Docker Image is a read-only blueprint or template that contains the app code, runtime, and instructions to run the app. A Docker Container is a live, running instance created from that image. Just like a class and an object in OOP, you can create and run multiple containers from a single image.

**Hindi Recall:** Docker Image ek read-only blueprint ya template hota hai jisme app aur uska setup hota hai.
Container us image ka ek running instance hota hai, bilkul class aur object ki tarah.
Ek hi image se aap multiple containers chala sakte hain.

### 3. [DF3. Difference between Docker and Virtual Machine (VM)](../DevOps-Cloud/Docker/Answers/01%20-%20Docker%20Fundamentals/DF03%20-%20Difference%20between%20Docker%20and%20Virtual%20Machine%20(VM).md)
A Virtual Machine virtualizes an entire computer, including a full guest operating system on top of a hypervisor, which takes gigabytes of RAM and minutes to boot. Docker containers share the host machine's OS kernel and only package the app and its dependencies. Because there is no separate guest OS, containers use much less memory and start in milliseconds or seconds.

**Hindi Recall:** VM mein har machine ke liye ek alag poora OS install hota hai, isliye woh heavy aur slow hota hai.
Docker container host ke OS kernel ko share karta hai aur sirf app aur dependencies rakhta hai.
Is wajah se Docker bahut fast start hota hai aur kam RAM aur disk leta hai.

### 4. [DF4. What is Dockerfile and its main instructions](../DevOps-Cloud/Docker/Answers/01%20-%20Docker%20Fundamentals/DF04%20-%20What%20is%20Dockerfile%20and%20its%20main%20instructions.md)
A Dockerfile is a plain text file that contains step-by-step instructions to build a Docker image. It tells Docker which base OS or runtime to start from, which files to copy, what dependencies to install, and which command to run when the container starts. Every instruction in a Dockerfile creates a new layer in the image.

**Hindi Recall:** Dockerfile ek simple text file hoti hai jisme Docker image banane ke step-by-step rules likhe hote hain.
Isme `FROM`, `WORKDIR`, `COPY`, `RUN`, aur `CMD` jaise main instructions hote hain.
Docker is file ko padh kar automatic image build kar deta hai.

### 5. [DF5. What is .dockerignore and why is it important](../DevOps-Cloud/Docker/Answers/01%20-%20Docker%20Fundamentals/DF05%20-%20What%20is%20.dockerignore%20and%20why%20is%20it%20important.md)
A `.dockerignore` file works just like `.gitignore`—it tells Docker which files and folders to skip when sending the build context to the Docker daemon. For Node.js apps, ignoring `node_modules`, `.git`, and `.env` makes builds much faster and keeps images small. It also improves security by preventing secrets like `.env` files from accidentally getting baked into the image.

**Hindi Recall:** `.dockerignore` bilkul `.gitignore` ki tarah kaam karta hai aur build ke time faltu files ko skip karta hai.
Isse `node_modules` aur `.env` jaisi files image ke andar copy nahi hoti.
Iska fayda yeh hai ki build fast hota hai, image chhoti banti hai, aur secrets safe rehte hain.

### 6. [DF6. Common Docker Commands Cheat Sheet](../DevOps-Cloud/Docker/Answers/01%20-%20Docker%20Fundamentals/DF06%20-%20Common%20Docker%20Commands%20Cheat%20Sheet.md)
In daily work, we use a small set of Docker CLI commands to build images, run containers, inspect logs, and clean up unused resources. Knowing the lifecycle commands—like `build`, `run`, `ps`, `logs`, `exec`, and `stop`—covers almost 90% of day-to-day Docker usage. We also use `docker system prune` to free up disk space from old images and stopped containers.

**Hindi Recall:** Daily Docker kaam mein `build`, `run`, `ps`, `logs`, `exec`, aur `stop` sabse zyada use hote hain.
`logs` se output dekhte hain aur `exec -it` se chalte hue container ke andar shell khol sakte hain.
Unused images aur containers hatane ke liye `docker system prune` use karte hain.

## 02 - Images, Layers and Node.js Best Practices

### 7. [DI1. How Docker Image Layers and Build Cache Work](../DevOps-Cloud/Docker/Answers/02%20-%20Images%2C%20Layers%20and%20Node.js%20Best%20Practices/DI01%20-%20How%20Docker%20Image%20Layers%20and%20Build%20Cache%20Work.md)
Each instruction in a Dockerfile creates a read-only layer stacked on top of the previous one. When you rebuild an image, Docker checks if an instruction or its files have changed; if not, it reuses the cached layer instead of running it again. In Node.js, we copy `package.json` and run `npm install` before copying our source code, so code changes don't re-trigger dependency installation.

**Hindi Recall:** Dockerfile ki har instruction ek alag read-only layer banati hai aur Docker use cache karke rakhta hai.
Agar koi layer change nahi hui, toh Docker cache se reuse kar leta hai, par ek layer badalne par uske baad ki saari layers rebuild hoti hain.
Isliye Node.js mein pehle `package.json` copy karke `npm ci` chalate hain aur baad mein code copy karte hain.

### 8. [DI2. Difference between COPY and ADD in Dockerfile](../DevOps-Cloud/Docker/Answers/02%20-%20Images%2C%20Layers%20and%20Node.js%20Best%20Practices/DI02%20-%20Difference%20between%20COPY%20and%20ADD%20in%20Dockerfile.md)
Both `COPY` and `ADD` copy files from your local machine into the Docker image, but `COPY` is simple, explicit, and recommended for almost all cases. `ADD` has extra hidden features: it can automatically extract `.tar` archives and download files from a remote URL. Because `COPY` is more predictable and transparent, Docker best practices recommend always using `COPY` unless you specifically need auto-extraction.

**Hindi Recall:** `COPY` aur `ADD` dono local files ko image mein copy karne ke kaam aate hain.
`ADD` mein extra features hain jaise `.tar` file auto-extract karna aur remote URL se download karna.
Best practice yeh hai ki hamesha `COPY` use karein kyunki woh simple aur predictable hai.

### 9. [DI3. Difference between CMD and ENTRYPOINT](../DevOps-Cloud/Docker/Answers/02%20-%20Images%2C%20Layers%20and%20Node.js%20Best%20Practices/DI03%20-%20Difference%20between%20CMD%20and%20ENTRYPOINT.md)
`ENTRYPOINT` defines the main executable that always runs when the container starts, while `CMD` provides default arguments that can be easily overridden from the command line. If you only use `CMD`, passing a command to `docker run` replaces it completely. Together, `ENTRYPOINT` sets the fixed command (like `node`), and `CMD` sets the default argument (like `server.js`).

**Hindi Recall:** `ENTRYPOINT` woh main command set karta hai jo container start hote hi hamesha chalti hai.
`CMD` default arguments deta hai jinhe `docker run` ke time easily override kiya ja sakta hai.
Dono ko saath use karne par `ENTRYPOINT` fixed command banta hai aur `CMD` uske default arguments.

### 10. [DI4. What is Multi-Stage Docker Build (for Node.js)](../DevOps-Cloud/Docker/Answers/02%20-%20Images%2C%20Layers%20and%20Node.js%20Best%20Practices/DI04%20-%20What%20is%20Multi-Stage%20Docker%20Build%20(for%20Node.js).md)
A multi-stage build uses multiple `FROM` statements in a single Dockerfile so you can build your app in one stage and copy only the final output into a clean, minimal image. For a TypeScript or frontend Node.js app, the first stage installs devDependencies and compiles the code, while the final stage only has production dependencies and the `dist/` folder. This shrinks image size dramatically and removes build tools and source files from production.

**Hindi Recall:** Multi-stage build mein hum ek hi Dockerfile ke andar multiple `FROM` stages use karte hain.
Pehle stage mein app build/compile hoti hai, aur final stage mein sirf `dist/` aur production files copy hoti hain.
Isse devDependencies aur extra build tools production image mein nahi jaate, aur image bahut chhoti banti hai.

### 11. [DI5. How to Reduce Docker Image Size (Alpine, npm ci, non-root)](../DevOps-Cloud/Docker/Answers/02%20-%20Images%2C%20Layers%20and%20Node.js%20Best%20Practices/DI05%20-%20How%20to%20Reduce%20Docker%20Image%20Size%20(Alpine%2C%20npm%20ci%2C%20non-root).md)
We can reduce a Node.js Docker image from over 1 GB down to around 100–150 MB using a few simple practices. First, use a lightweight base image like `node:20-alpine` instead of the full Debian image. Second, use `npm ci --omit=dev` with a `.dockerignore` file and multi-stage builds so only production files are included.

**Hindi Recall:** Docker image ka size kam karne ke liye sabse pehle `node:20-alpine` jaisa chhota base image use karein.
`npm ci --omit=dev` se sirf production packages install karein aur `.dockerignore` mein `node_modules` aur `.git` daalein.
Multi-stage build aur `USER node` use karne se image fast, chhoti, aur secure banti hai.

### 12. [DI6. Writing a Production Dockerfile for Node.js](../DevOps-Cloud/Docker/Answers/02%20-%20Images%2C%20Layers%20and%20Node.js%20Best%20Practices/DI06%20-%20Writing%20a%20Production%20Dockerfile%20for%20Node.js.md)
A production-ready Node.js Dockerfile focuses on small size, fast builds, and security. We start with an Alpine base image, set `NODE_ENV=production`, copy `package*.json` first for layer caching, and install only production dependencies using `npm ci --omit=dev`. Finally, we switch to the built-in non-root `node` user and use exec-form `CMD` so the app handles shutdown signals cleanly.

**Hindi Recall:** Production Node.js Dockerfile mein hum size, speed, aur security teenon ka dhyaan rakhte hain.
Isme `node:20-alpine`, `NODE_ENV=production`, `npm ci --omit=dev`, aur cache ke liye pehle `package.json` copy karte hain.
Security ke liye `USER node` (non-root) set karte hain aur exec form mein `CMD` chalate hain.

## 03 - Volumes, Networking and Docker Compose

### 13. [DN1. What are Docker Volumes vs Bind Mounts](../DevOps-Cloud/Docker/Answers/03%20-%20Volumes%2C%20Networking%20and%20Docker%20Compose/DN01%20-%20What%20are%20Docker%20Volumes%20vs%20Bind%20Mounts.md)
Containers are ephemeral, meaning their data is lost when the container is deleted, so we use Volumes or Bind Mounts to persist data. Docker Volumes are fully managed by Docker in its own storage area and are the best choice for databases in production. Bind Mounts link a specific folder on your host machine directly into the container, which is great in development for live code reloading.

**Hindi Recall:** Container delete hone par uska data chala jata hai, isliye data save rakhne ke liye Volumes ya Bind Mounts use karte hain.
Docker Volume ko Docker khud manage karta hai aur yeh production databases ke liye best hota hai.
Bind Mount aapke local folder ko container se jodta hai, jo development mein live code reload ke kaam aata hai.

### 14. [DN2. Docker Networking (Bridge, Host, None)](../DevOps-Cloud/Docker/Answers/03%20-%20Volumes%2C%20Networking%20and%20Docker%20Compose/DN02%20-%20Docker%20Networking%20(Bridge%2C%20Host%2C%20None).md)
Docker networking lets containers talk to each other and to the outside world securely. The default is the **Bridge** network, which gives each container its own private IP and isolates them from the host. **Host** network removes isolation and shares the host's network directly for maximum performance, while **None** disables all networking for complete isolation.

**Hindi Recall:** Docker networking se containers aapas mein aur bahar ke network se connect hote hain.
**Bridge** default network hai jisme containers ko private IP milti hai aur woh isolated rehte hain.
**Host** network mein container seedha host ka network use karta hai, aur **None** mein koi network nahi hota.

### 15. [DN3. What is Port Mapping (-p 3000:3000) and EXPOSE](../DevOps-Cloud/Docker/Answers/03%20-%20Volumes%2C%20Networking%20and%20Docker%20Compose/DN03%20-%20What%20is%20Port%20Mapping%20(-p%203000%203000)%20and%20EXPOSE.md)
`EXPOSE 3000` in a Dockerfile is mainly documentation—it tells developers which port the app listens on inside the container, but it does not open the port to your machine. To actually access the app from your browser or host machine, you must use `-p` (port mapping) when running the container. For example, `-p 8080:3000` forwards traffic from port `8080` on your host to port `3000` inside the container.

**Hindi Recall:** Dockerfile mein `EXPOSE 3000` sirf ek documentation hoti hai jo batati hai ki app kis port pe chal rahi hai.
Asli mein bahar se access karne ke liye `docker run` mein `-p 8080:3000` (port mapping) lagana padta hai.
Left side host (laptop/server) ka port hota hai aur right side container ke andar ka port hota hai.

### 16. [DN4. What is Docker Compose and why use it](../DevOps-Cloud/Docker/Answers/03%20-%20Volumes%2C%20Networking%20and%20Docker%20Compose/DN04%20-%20What%20is%20Docker%20Compose%20and%20why%20use%20it.md)
Docker Compose is a tool for defining and running multi-container applications using a single YAML file (`docker-compose.yml`). Instead of typing long `docker run` commands for your Node.js API, MongoDB, and Redis one by one, you describe all services, networks, and volumes in one place. Then you can start or stop the entire stack with a single command: `docker compose up` or `docker compose down`.

**Hindi Recall:** Docker Compose ek tool hai jo multiple containers (jaise Node + Mongo + Redis) ko ek single `docker-compose.yml` file se manage karta hai.
Alag-alag `docker run` commands chalane ki jagah aap ek hi command `docker compose up` se poora stack start kar sakte hain.
Yeh automatically shared network aur volumes bhi setup kar deta hai.

### 17. [DN5. Writing docker-compose.yml for Node + MongoDB + Redis](../DevOps-Cloud/Docker/Answers/03%20-%20Volumes%2C%20Networking%20and%20Docker%20Compose/DN05%20-%20Writing%20docker-compose.yml%20for%20Node%20%2B%20MongoDB%20%2B%20Redis.md)
In `docker-compose.yml`, we define three services under `services:`: our `api` (built from the local Dockerfile), `mongo`, and `redis`. We use `depends_on` so the database and cache start before the API, and we attach a named volume to MongoDB so database records aren't lost on restart. Inside the Node app, we connect using the service names `mongo` and `redis` instead of `localhost`.

**Hindi Recall:** `docker-compose.yml` mein hum `api`, `mongo`, aur `redis` ko alag-alag `services` ke roop mein define karte hain.
MongoDB ka data safe rakhne ke liye `volumes` lagate hain aur startup order ke liye `depends_on` use karte hain.
Node app ke env variables mein `localhost` ki jagah service name `mongo` aur `redis` likhte hain.

### 18. [DN6. How Containers Talk to Each Other by Service Name](../DevOps-Cloud/Docker/Answers/03%20-%20Volumes%2C%20Networking%20and%20Docker%20Compose/DN06%20-%20How%20Containers%20Talk%20to%20Each%20Other%20by%20Service%20Name.md)
When containers run on the same Docker Compose network or a user-defined bridge network, Docker runs an internal DNS server. This DNS automatically resolves each container's or service's name to its private IP address. That is why in a Node.js app we connect to `mongodb://mongo:27017` instead of `localhost`, because `localhost` inside a container refers only to that container itself.

**Hindi Recall:** Jab containers ek hi Docker Compose ya custom bridge network pe hote hain, toh Docker ka internal DNS service name ko IP mein convert karta hai.
Isliye Node.js container se database connect karne ke liye `localhost` nahi, balki service name (jaise `mongo`) use karte hain.
Container ke andar `localhost` sirf usi container ko point karta hai, host ya doosre container ko nahi.

## 04 - Production, Security and Debugging

### 19. [DP1. Passing Environment Variables Safely in Docker](../DevOps-Cloud/Docker/Answers/04%20-%20Production%2C%20Security%20and%20Debugging/DP01%20-%20Passing%20Environment%20Variables%20Safely%20in%20Docker.md)
Never hardcode secrets like API keys or database passwords in a Dockerfile using `ENV` or `COPY .env`, because anyone who pulls the image can read them in image history. Instead, pass environment variables at runtime using `docker run -e`, `--env-file .env`, or `env_file` in Docker Compose. In production (like Kubernetes or ECS), inject secrets using secret managers or orchestrator secrets.

**Hindi Recall:** Dockerfile ke andar kabhi bhi `.env` copy ya passwords hardcode nahi karne chahiye, kyunki image history se koi bhi unhe dekh sakta hai.
Secrets aur config hamesha container chalate waqt `-e` ya `--env-file` se runtime pe pass karein.
Production mein AWS Secrets Manager ya Kubernetes Secrets use karna best rehta hai.

### 20. [DP2. What is HEALTHCHECK and Restart Policies in Docker](../DevOps-Cloud/Docker/Answers/04%20-%20Production%2C%20Security%20and%20Debugging/DP02%20-%20What%20is%20HEALTHCHECK%20and%20Restart%20Policies%20in%20Docker.md)
`HEALTHCHECK` is a Dockerfile instruction that periodically runs a command (like hitting `/health`) to verify that your app is actually working, not just that the process is running. Restart policies (like `--restart unless-stopped`) tell Docker what to do if a container crashes or the server reboots. Together, they keep production services reliable and self-healing.

**Hindi Recall:** `HEALTHCHECK` Dockerfile mein lagate hain taaki Docker check kar sake ki app sach mein respond kar raha hai ya hang ho gaya hai.
Restart policies (jaise `--restart unless-stopped`) batati hain ki container crash hone ya server reboot hone par use dobara start karna hai ya nahi.
Dono milkar production app ko self-healing aur reliable banate hain.

### 21. [DP3. Running Containers as Non-Root User (Security)](../DevOps-Cloud/Docker/Answers/04%20-%20Production%2C%20Security%20and%20Debugging/DP03%20-%20Running%20Containers%20as%20Non-Root%20User%20(Security).md)
By default, processes inside a Docker container run as `root`, which is a security risk—if an attacker exploits your Node.js app and escapes the container, they could gain root privileges on the host. To prevent this, we use the `USER` instruction in the Dockerfile to run the app as a non-root user. Official Node.js images already include a built-in `node` user specifically for this purpose.

**Hindi Recall:** By default Docker container ke andar app `root` user se chalta hai, jo security ke liye risky hota hai.
Agar koi app hack kar le, toh root access hone se host server ko bhi nuksan ho sakta hai.
Isliye Dockerfile mein `USER node` aur `COPY --chown=node:node` lagakar app ko non-root user se chalate hain.

### 22. [DP4. Debugging Containers (docker logs, exec, inspect, stats)](../DevOps-Cloud/Docker/Answers/04%20-%20Production%2C%20Security%20and%20Debugging/DP04%20-%20Debugging%20Containers%20(docker%20logs%2C%20exec%2C%20inspect%2C%20stats).md)
When a container misbehaves or crashes, Docker gives us four main debugging commands. We use `docker logs` to read console output and errors, and `docker exec -it` to open a shell inside a running container. For deeper issues, `docker inspect` shows the full JSON config (IPs, mounts, env vars), and `docker stats` shows live CPU and memory usage.

**Hindi Recall:** Container debug karne ke liye char main commands use hote hain: `logs`, `exec`, `inspect`, aur `stats`.
`docker logs` se app ke errors dekhte hain aur `docker exec -it` se container ke andar shell khol kar files check karte hain.
`docker inspect` se IP aur config milti hai, aur `docker stats` se live CPU aur RAM usage dikhta hai.

### 23. [DP5. Containerizing and Pushing Images to Docker Hub / ECR](../DevOps-Cloud/Docker/Answers/04%20-%20Production%2C%20Security%20and%20Debugging/DP05%20-%20Containerizing%20and%20Pushing%20Images%20to%20Docker%20Hub%20-%20ECR.md)
To deploy a Docker image to the cloud, we build it locally, tag it with the registry address and version, log in, and push it. For Docker Hub, the tag format is `username/repo:tag`, while for AWS ECR it is `<account>.dkr.ecr.<region>.amazonaws.com/repo:tag`. Using version tags like `v1.0.0` or Git commit SHAs instead of `latest` makes rollbacks easy and safe.

**Hindi Recall:** Image ko cloud pe bhejne ke liye pehle build karte hain, phir registry ke naam se tag karke push karte hain.
Docker Hub ke liye `docker login` aur AWS ECR ke liye AWS CLI se login karke `docker push` chalate hain.
Hamesha `latest` ki jagah version tag (jaise `v1.0.0`) use karein taaki rollback karna aasan rahe.

### 24. [DP6. Docker vs Kubernetes (Basics for Interviews)](../DevOps-Cloud/Docker/Answers/04%20-%20Production%2C%20Security%20and%20Debugging/DP06%20-%20Docker%20vs%20Kubernetes%20(Basics%20for%20Interviews).md)
Docker and Kubernetes are not competitors—they work together. Docker is a platform for building, packaging, and running containers on a single machine. Kubernetes (K8s) is a container orchestrator that manages hundreds of Docker containers across a cluster of servers, handling auto-scaling, load balancing, and self-healing automatically.

**Hindi Recall:** Docker aur Kubernetes ek doosre ke competitor nahi hain, balki saath mein kaam karte hain.
Docker container banata aur ek machine par chalata hai, jabki Kubernetes multiple servers par hazaaron containers ko manage karta hai.
Kubernetes auto-scaling, load balancing, aur failed containers ko automatic restart karne ka kaam sambhalta hai.

