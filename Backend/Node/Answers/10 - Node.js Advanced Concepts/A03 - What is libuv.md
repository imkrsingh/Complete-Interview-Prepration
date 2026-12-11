# A3. What is libuv?

**Interview Answer (Simple):**
`libuv` is a C library built into Node.js that runs the Event Loop and handles asynchronous operations behind the scenes.
Because JavaScript itself cannot talk directly to your computer's files or network cards, Node uses `libuv` to talk to Windows, macOS, or Linux in one consistent way.
For network requests like HTTP or TCP, `libuv` uses the operating system's built-in async features directly.
For tasks that don't have easy OS async support—like file reading, DNS lookups, compression, and cryptography—`libuv` runs them on a background thread pool of 4 threads by default.

**Key Points:**
- Powers Node's Event Loop and makes async code work the same on Windows, macOS, and Linux.
- Default thread pool has 4 threads (can be increased with `UV_THREADPOOL_SIZE`).
- Thread pool handles `fs` (files), `dns.lookup()`, `crypto`, and `zlib`.
- Network I/O (HTTP, TCP sockets) skips the thread pool and uses OS-level async APIs.
- You never import `libuv` directly; Node's core modules call it automatically.

**Hindi Summary:**
`libuv` ek C library hai jo Node.js ke andar Event Loop aur background async kaam sambhalti hai.
Network calls ye seedha OS se karwati hai, lekin file system, crypto aur DNS jaise kaam apne 4-thread pool mein chalati hai.
Agar heavy file ya crypto tasks queue hone lagein, to `UV_THREADPOOL_SIZE` badha kar threads increase kar sakte hain.
