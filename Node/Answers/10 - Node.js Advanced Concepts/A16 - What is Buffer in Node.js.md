# A16. What is Buffer in Node.js?

**Interview Answer (Simple):**
A Buffer is a fixed-size chunk of raw binary memory (bytes) stored outside V8's normal JavaScript heap.
JavaScript strings are great for text, not raw bytes—so Node uses Buffers to work directly with binary data like files, images, TCP network packets, and encryption.
You usually create them with `Buffer.from()` or `Buffer.alloc()`, and convert them to readable formats like `utf8`, `hex`, or `base64` using `.toString()`.
One common detail to watch out for is that `buf.length` counts bytes, not text characters, and `Buffer.allocUnsafe()` can expose leftover memory until overwritten.

**Key Points:**
- Holds raw binary bytes outside V8's garbage-collected JS heap; size cannot be resized later.
- `Buffer.alloc(size)` creates safe zero-filled bytes; `Buffer.allocUnsafe(size)` is faster but uncleaned.
- `buf.length` returns byte count (e.g., an emoji is 4 bytes, not 1).
- `.subarray()` (and `.slice()`) shares memory with the original Buffer instead of copying.

**Example:**
```js
const buf = Buffer.from('Node');
console.log(buf);                     // <Buffer 4e 6f 64 65>
console.log(buf.length);              // 4 bytes
console.log(buf.toString('base64'));  // 'Tm9kZQ=='
```

**Hindi Summary:**
Buffer raw binary data (bytes) rakhne ka fixed-size block hai jo V8 heap ke bahar store hota hai.
JavaScript strings text ke liye hain, isliye files, images, network packets aur crypto handle karne ke liye Node Buffer use karta hai.
`buf.length` bytes batata hai characters nahi, aur `Buffer.alloc()` safe zero-filled memory deta hai.
