# DI2. Difference between COPY and ADD in Dockerfile

**Interview Answer (Simple):**
Both `COPY` and `ADD` copy files from your local machine into the Docker image, but `COPY` is simple, explicit, and recommended for almost all cases. `ADD` has extra hidden features: it can automatically extract `.tar` archives and download files from a remote URL. Because `COPY` is more predictable and transparent, Docker best practices recommend always using `COPY` unless you specifically need auto-extraction.

**Key Points:**
- `COPY` only copies local files and folders into the image.
- `ADD` can also download remote URLs and auto-extract local `.tar` / `.zip` files.
- `COPY` is preferred for clarity, security, and predictable caching.
- Use `RUN curl` + extract instead of `ADD` for remote downloads to keep layers clean.

**Example:**
```dockerfile
# Recommended for normal files
COPY package.json /app/

# ADD auto-extracts tar archives
ADD bundle.tar.gz /app/
```

**Hindi Summary:**
`COPY` aur `ADD` dono local files ko image mein copy karne ke kaam aate hain.
`ADD` mein extra features hain jaise `.tar` file auto-extract karna aur remote URL se download karna.
Best practice yeh hai ki hamesha `COPY` use karein kyunki woh simple aur predictable hai.
