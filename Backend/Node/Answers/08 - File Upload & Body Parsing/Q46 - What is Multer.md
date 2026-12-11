# Q46. What is Multer?

**Interview Answer (Simple):**
Multer is a popular Express middleware used to handle `multipart/form-data`, which is the format browsers use to upload files. It reads the incoming file data and attaches it to the request object as `req.file` for a single upload or `req.files` for multiple uploads. It also gives you built-in options to choose where files are saved—either on local disk or in memory—and to limit file size and type.

**Key Points:**
- Built on top of **Busboy** for fast, stream-based file parsing.
- Gives you `req.file` (single) or `req.files` (multiple), plus text fields in `req.body`.
- Supports **DiskStorage** (save to folder) and **MemoryStorage** (keep as Buffer for S3/Cloudinary).
- Provides `limits` (max file size) and `fileFilter` (allowed file types) for validation.

**Example:**
```js
const multer = require('multer');
const upload = multer({ dest: 'uploads/' });

app.post('/avatar', upload.single('avatar'), (req, res) => {
  res.json({ path: req.file.path });
});
```

**Hindi Summary:**
Multer ek Express middleware hai jo `multipart/form-data` yani file uploads ko handle karta hai.
Ye uploaded file ko parse karke `req.file` ya `req.files` mein daal deta hai aur storage, size limit, aur type filter control karne deta hai.
Local folder ke liye `diskStorage` aur cloud (S3) upload ke liye `memoryStorage` use karte hain.
