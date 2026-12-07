# A18. What is the difference between readFile() and createReadStream()?

**Interview Answer (Simple):**
`fs.readFile()` reads an entire file into RAM first and only passes the data to your code once the whole file is loaded.
`fs.createReadStream()` reads the file piece by piece in small chunks (64 KB by default) and sends each chunk to you right away.
`readFile()` is simple and fine for small config or JSON files, while `createReadStream()` is much safer for large videos, logs, CSVs, or file downloads.
Using `readFile()` on large files under heavy traffic can quickly exhaust server memory and crash your app.

**Key Points:**
- `readFile()` buffers the full file in RAM; `createReadStream()` keeps memory flat (one chunk at a time).
- `createReadStream()` starts delivering bytes immediately (better time-to-first-byte for HTTP downloads).
- `createReadStream()` handles backpressure when piped into an HTTP response or another file.
- Rule of thumb: `readFile()` for small config files, `createReadStream()` for large or user-uploaded files.

**Example:**
```js
// Bad for large files: loads whole video into RAM
// const data = await fs.promises.readFile('video.mp4'); res.send(data);

// Good: streams chunks with minimal RAM
fs.createReadStream('video.mp4').pipe(res);
```

**Hindi Summary:**
`readFile()` poori file ko ek baar mein RAM mein load karta hai, jabki `createReadStream()` file ko 64 KB ke chhote chunks mein padhta hai.
Chhoti JSON ya config files ke liye `readFile()` theek hai, par badi files ya video streaming ke liye `createReadStream()` use karna chahiye warna server ki memory full ho sakti hai.
Streams se client ko pehla byte bhi turant milna shuru ho jata hai.
