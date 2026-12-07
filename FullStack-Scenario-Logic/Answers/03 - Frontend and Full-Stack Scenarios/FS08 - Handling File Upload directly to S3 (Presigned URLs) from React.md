# FS08. Handling File Upload directly to S3 (Presigned URLs) from React

**Interview Answer (Simple):**
Uploading large files through your Node server wastes bandwidth, memory, and blocks the server. Instead, React asks the Node backend for a short-lived S3 Presigned URL, which is a temporary permission link. React then uploads the file directly to S3 using a `PUT` request, and finally notifies the backend to save the file key in the database.

**Key Points:**
- Backend never touches the file bytes; it only generates a 60-second signed URL using AWS SDK.
- Always validate file type (`Content-Type`) and max size (`Content-Length` conditions) before generating the URL.
- Configure CORS on the S3 bucket to allow `PUT` requests from your frontend domain.
- Use `axios.put(presignedUrl, file, { onUploadProgress })` in React to show a smooth progress bar.

**Example:**
```js
// Backend: generate presigned PUT URL
const cmd = new PutObjectCommand({ Bucket: 'my-bucket', Key: fileKey, ContentType: type });
const uploadUrl = await getSignedUrl(s3, cmd, { expiresIn: 60 });

// Frontend: upload directly to S3
await fetch(uploadUrl, { method: 'PUT', body: file, headers: { 'Content-Type': file.type } });
```

**Hindi Summary:**
Badi files ko Node server ke through S3 bhejne se server slow aur heavy ho jata hai.
Isliye backend se 60-second ka Presigned URL lo aur React se file ko seedha S3 par `PUT` request se upload kar do.
