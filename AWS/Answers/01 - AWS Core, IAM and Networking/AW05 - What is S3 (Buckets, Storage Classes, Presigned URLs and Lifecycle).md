# AW05. What is S3 (Buckets, Storage Classes, Presigned URLs and Lifecycle)

**Interview Answer (Simple):**
Amazon S3 (Simple Storage Service) is an infinitely scalable object storage service used for storing files like images, videos, backups, and static frontend builds. You organize files inside **Buckets** using unique keys. To save costs, you can use **Lifecycle Rules** to automatically move old files to cheaper **Storage Classes** like S3 Standard-IA or Glacier. For secure uploads/downloads without making the bucket public, your Node.js server generates short-lived **Presigned URLs**.

**Key Points:**
- **99.999999999% (11 nines) durability** across multiple AZs by default.
- **Storage Classes:** `Standard` (frequent access), `Standard-IA` (infrequent), `Glacier` (archives/backups), `Intelligent-Tiering` (auto-optimizes).
- **Presigned URLs:** Temporary signed URLs so React/Mobile clients upload directly to S3 without routing heavy files through Node.js.
- **Lifecycle Policies:** Auto-move logs/backups to Glacier after 30 days or delete after 365 days.

**Example:**
```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

const url = await getSignedUrl(
  new S3Client({ region: "ap-south-1" }),
  new PutObjectCommand({ Bucket: "my-uploads", Key: "avatars/u1.png" }),
  { expiresIn: 300 }
);
```

**Hindi Summary:**
S3 ek scalable object storage hai files, images aur backups store karne ke liye. Purani files ko saste storage classes (Glacier) mein bhejne ke liye Lifecycle Rules lagate hain, aur secure direct uploads ke liye Presigned URLs use karte hain.
