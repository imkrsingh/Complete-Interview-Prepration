# Q2. Is Node.js single-threaded or multi-threaded?

**Interview Answer (Simple):**
Our JavaScript code in Node.js runs on a single main thread, which means one JavaScript task runs at a time.
However, Node.js is not completely single-threaded behind the scenes because it uses a helper library called `libuv`.
When there is a slow task like reading a file or encrypting a password, Node sends it to background worker threads so the main thread stays free for new users.

**Key Points:**
- JavaScript execution happens on one main thread (the Event Loop thread).
- `libuv` keeps a background thread pool (4 threads by default) for file system, DNS, and crypto work.
- Network calls (like HTTP requests) are handled by the operating system without using those pool threads.
- Heavy CPU calculations in JS can block the main thread and freeze responses for everyone.
- For heavy CPU work, you can use `worker_threads` or the `cluster` module across CPU cores.

**Hindi Summary:**
Humara JavaScript code ek hi main thread par chalta hai, ek time par ek kaam.
Lekin Node.js andar se background threads (`libuv`) use karta hai taaki file reading ya crypto jaise kaam main thread ko block na karein.
Agar heavy CPU calculation karni ho, to Worker Threads ya Cluster use karte hain.
