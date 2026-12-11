# Q47. How do you use Multer in Node.js?

**Interview Answer (Simple):**
First, you install Multer with `npm install multer` and configure a storage option—like `diskStorage` to choose the destination folder and filename. You can also add `limits` for max file size and a `fileFilter` to allow only specific file types like images or PDFs. Then you attach `upload.single('fieldName')` or `upload.array()` as middleware on your Express route. Inside the route handler, you read the file info from `req.file` or `req.files` and save its path to the database.

**Key Points:**
- Configure `multer.diskStorage()` for custom folder and unique filenames (or `memoryStorage()` for cloud).
- Add `limits: { fileSize: ... }` and `fileFilter` to block large or unsafe files.
- The field name in `upload.single('avatar')` must match the frontend form field name.
- Handle `multer.MulterError` in Express error middleware to return clean `400` responses.

**Example:**
```js
const storage = multer.diskStorage({
  destination: (req, file, cb) => cb(null, 'uploads/'),
  filename: (req, file, cb) => cb(null, `${Date.now()}-${file.originalname}`)
});
const upload = multer({ storage, limits: { fileSize: 5 * 1024 * 1024 } });
app.post('/profile', upload.single('avatar'), (req, res) => {
  res.json({ file: req.file.filename });
});
```

**Hindi Summary:**
Pehle `multer` install karke `diskStorage` (ya `memoryStorage`), size `limits`, aur `fileFilter` set karte hain.
Phir route par `upload.single('fieldname')` ya `upload.array()` middleware lagate hain, jahan field name frontend se match hona chahiye.
Route handler mein `req.file` se file detail mil jaati hai aur uska path DB mein save kar lete hain.
