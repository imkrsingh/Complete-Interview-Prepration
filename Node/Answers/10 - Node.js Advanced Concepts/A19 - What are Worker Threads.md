# A19. What are Worker Threads?

**Interview Answer (Simple):**
Worker Threads (from Node's `worker_threads` module) let you run heavy JavaScript code in parallel on separate threads inside the same Node process.
Because Node's main Event Loop runs on a single thread, heavy CPU work like resizing images, generating PDFs, or parsing huge files blocks all other users.
Each Worker Thread gets its own JavaScript engine and Event Loop, talks to the main thread via messages (`postMessage`), and can even share memory using `SharedArrayBuffer`.
You should use Worker Threads only for CPU-heavy work—never for normal I/O like database or API calls, which the Event Loop already handles efficiently.

**Key Points:**
- Runs JS in parallel threads inside one process without blocking the main Event Loop.
- Each worker has its own V8 instance, memory, and Event Loop; communicates via `postMessage`.
- Can share raw memory directly between threads using `SharedArrayBuffer` and `Atomics`.
- Ideal for image/video processing, heavy math, encryption, and large CSV/JSON parsing—not I/O.

**Example:**
```js
const { Worker } = require('worker_threads');
const worker = new Worker('./heavy-task.js', { workerData: { count: 1e8 } });
worker.on('message', (result) => console.log('Done:', result));
worker.on('error', (err) => console.error(err));
```

**Hindi Summary:**
Worker Threads ek hi Node process ke andar alag threads par JavaScript parallel chalate hain taaki heavy CPU kaam main Event Loop ko block na kare.
Har worker ka apna V8 aur Event Loop hota hai aur ye `postMessage` se data bhejta hai (aur `SharedArrayBuffer` se memory share kar sakta hai).
I/O calls ke liye iski zaroorat nahi hai — ye sirf image processing, crypto ya heavy calculation ke liye use hota hai.
