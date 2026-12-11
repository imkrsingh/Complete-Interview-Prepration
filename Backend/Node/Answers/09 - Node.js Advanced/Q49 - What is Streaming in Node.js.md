# Q49. What is Streaming in Node.js?

**Interview Answer (Simple):**
Streaming in Node.js means reading or writing data piece by piece in small chunks instead of loading the entire file into memory at once. For example, if a user downloads a 2 GB video, loading it all into RAM would crash the server, so we stream it bit by bit. Streams keep memory usage very low and let the user start receiving data right away. Node.js has four types of streams: Readable, Writable, Duplex, and Transform.

**Key Points:**
- **Memory efficient:** Processes huge files in small chunks instead of loading all into RAM.
- **Fast response:** Data starts flowing immediately without waiting for the whole file.
- **4 types:** Readable (`fs.createReadStream`), Writable (`res`), Duplex (TCP socket), Transform (`zlib.createGzip`).
- **Backpressure & `pipeline`:** `.pipe()` or `stream/promises` `pipeline()` pauses reading if writing is slower.

**Example:**
```js
const fs = require('fs');

app.get('/video', (req, res) => {
  fs.createReadStream('movie.mp4').pipe(res);
});
```

**Hindi Summary:**
Streaming ka matlab hai data ko ek baar mein poora RAM mein load kiye bina chhote-chhote chunks mein process karna.
Isse memory bahut kam use hoti hai aur bade files ya video turant client tak pahunchne lagte hain.
Node mein 4 types hote hain—Readable, Writable, Duplex, Transform—aur `.pipe()` ya `pipeline()` se data flow hota hai.
