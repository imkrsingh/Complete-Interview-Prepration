# DP5. Containerizing and Pushing Images to Docker Hub / ECR

**Interview Answer (Simple):**
To deploy a Docker image to the cloud, we build it locally, tag it with the registry address and version, log in, and push it. For Docker Hub, the tag format is `username/repo:tag`, while for AWS ECR it is `<account>.dkr.ecr.<region>.amazonaws.com/repo:tag`. Using version tags like `v1.0.0` or Git commit SHAs instead of `latest` makes rollbacks easy and safe.

**Key Points:**
- Build with a meaningful tag (`v1.0.0`, not just `latest`).
- Authenticate first (`docker login` for Docker Hub; `aws ecr get-login-password` for ECR).
- Tag the image with the full registry path using `docker tag`.
- Push the image with `docker push` so servers or Kubernetes can pull it.

**Example:**
```bash
# Docker Hub workflow
docker login
docker build -t my-api:v1.0.0 .
docker tag my-api:v1.0.0 myuser/my-api:v1.0.0
docker push myuser/my-api:v1.0.0
```

**Hindi Summary:**
Image ko cloud pe bhejne ke liye pehle build karte hain, phir registry ke naam se tag karke push karte hain.
Docker Hub ke liye `docker login` aur AWS ECR ke liye AWS CLI se login karke `docker push` chalate hain.
Hamesha `latest` ki jagah version tag (jaise `v1.0.0`) use karein taaki rollback karna aasan rahe.
