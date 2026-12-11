# A17. What are Streams in Node.js and their types?

**Interview Answer (Simple):**
Streams let Node.js read or write data piece by piece in small chunks instead of loading the entire file or payload into memory at once.
This keeps RAM usage low when handling huge files and lets you start sending data to the client right away without waiting for the whole thing to load.
Streams are built on `EventEmitter` and come in four types: **Readable** (reading data), **Writable** (writing data), **Duplex** (reading and writing independently), and **Transform** (modifying data as it flows through).
They also manage **backpressure**, which automatically slows down a fast reader when a slow writer can't keep up.

**Key Points:**
- Four types: **Readable** (`fs.createReadStream`), **Writable** (`res`, `fs.createWriteStream`), **Duplex** (TCP socket), **Transform** (`zlib` gzip).
- Process gigabyte files using just a few megabytes of RAM.
- **Backpressure** prevents memory overflow when writing is slower than reading.
- Prefer `pipeline()` from `stream/promises` over `.pipe()` because it handles errors and cleanup safely.

**Example:**
```js
const { pipeline } = require('stream/promises');
await pipeline(
  fs.createReadStream('big.log'),
  require('zlib').createGzip(),
  fs.createWriteStream('big.log.gz')
);
```

**Hindi Summary:**
Streams data ko ek saath memory mein load karne ke bajay chhote-chhote chunks mein read ya write karte hain, jisse RAM kam lagti hai.
Iske 4 types hain: Readable (padhna), Writable (likhna), Duplex (dono ek saath), aur Transform (beech mein data modify karna, jaise zip).
Production mein `.pipe()` se better `pipeline()` use karo kyunki ye backpressure ke saath errors aur cleanup bhi sambhalta hai.
