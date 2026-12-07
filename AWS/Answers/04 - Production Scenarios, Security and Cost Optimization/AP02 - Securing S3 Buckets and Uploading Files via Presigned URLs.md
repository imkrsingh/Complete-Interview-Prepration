# AP02. Securing S3 Buckets and Uploading Files via Presigned URLs

**Interview Answer (Simple):**
Never make an S3 bucket public-writable or route large file uploads through your Node.js server (which wastes RAM and bandwidth). Instead, enable **Block All Public Access** on S3, serve files through **CloudFront with OAC (Origin Access Control)**, and use **Presigned URLs** for uploads. When a user wants to upload a file, your Node.js API verifies auth, checks file type/size limits, generates a short-lived Presigned URL (e.g., 2 minutes), and the browser uploads directly to S3.

**Key Points:**
- **Block Public Access:** Keep enabled at bucket and account level; use CloudFront OAC for reads.
- **Encryption:** Default SSE-S3 or KMS encryption (`AES256` / `aws:kms`) at rest + HTTPS (`aws:SecureTransport`) in transit.
- **Presigned URL Safety:** Restrict `ContentType`, max file size (via Presigned POST policy), and short expiry (`60–300s`).
- **CORS:** Configure S3 bucket CORS to allow `PUT` only from your frontend domain.

**Example:**
```text
1. React -> POST /api/upload-url (Auth JWT) -> Node.js validates & returns Presigned PUT URL
2. React -> PUT <presigned-url> (File goes directly to S3, bypassing Node.js)
3. S3 Event -> Lambda (optional: virus scan / image resize)
```

**Hindi Summary:**
S3 bucket ko hamesha private rakhein (Block Public Access ON) aur files CloudFront OAC se serve karein. Uploads ke liye Node.js se file pass karne ke bajay short-lived Presigned URL generate karke browser se direct S3 par upload karwayein.
