# Q45. What is file uploading in Node.js?

**Interview Answer (Simple):**
File uploading in Node.js means receiving a file sent by a client—like a profile photo or PDF—and saving it on your server or in cloud storage. Clients send files using `multipart/form-data` instead of normal JSON, so `express.json()` cannot read them. On the backend, we use middleware like **Multer** or **Busboy** to parse the file, check its size and type, and save it. We then store only the file's URL or path in the database.

**Key Points:**
- **Format:** Files are sent as `multipart/form-data` streams, not JSON.
- **Parsing:** Middleware like Multer or Busboy reads the incoming file chunks.
- **Validation:** Always enforce file size limits and allowed MIME types.
- **Storage:** Use local disk for simple apps, or cloud storage (AWS S3, Cloudinary) in production.

**Example:**
```js
// Client sends FormData with field name "file"
app.post('/upload', upload.single('file'), (req, res) => {
  res.json({ filename: req.file.filename, size: req.file.size });
});
```

**Hindi Summary:**
File uploading mein client `multipart/form-data` ke through file bhejta hai, jise `express.json()` parse nahi kar sakta.
Server par Multer ya Busboy middleware file ko read aur validate (size/type) karke save karti hai.
Production mein files ko S3 ya Cloudinary par save karte hain aur database mein sirf unka URL store karte hain.
