# BS06. Upload 500MB Video or Export 100k Rows CSV Without Crashing RAM

**Interview Answer (Simple):**
If we load a 500MB file or 100k rows into memory at once, Node.js will run out of RAM and crash. For large uploads, the best approach is a direct-to-S3 pre-signed URL so the file never passes through our Node server, or streaming chunks directly to disk/S3 using `busboy` or `stream.pipeline`. For exporting 100k rows, I stream rows from the database using a cursor and pipe them straight into the HTTP response as CSV chunks. That keeps RAM usage flat and tiny, around a few megabytes.

**Key Points:**
- Use S3 pre-signed URLs so large uploads bypass the Node.js server.
- If uploading through Node, use streams (`pipeline`) instead of `fs.readFile`.
- For large CSV exports, use a DB cursor/stream and pipe chunks to `res`.
- Never build a giant array or string of 100k rows in memory.

**Example:**
```js
app.get("/export-csv", async (req, res) => {
  res.setHeader("Content-Type", "text/csv");
  const dbStream = db.queryStream("SELECT id, name, email FROM users");
  await pipeline(dbStream, csvStringifyTransform(), res);
});
```

**Hindi Summary:**
500MB upload ke liye S3 pre-signed URL best hai taaki file Node server pe aaye hi na.
100k CSV export ke liye DB cursor se data stream karke seedha response mein pipe karte hain, RAM crash nahi hoti.
