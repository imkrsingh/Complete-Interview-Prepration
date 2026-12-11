# Q3. How does Node.js handle asynchronous operations?

**Interview Answer (Simple):**
Asynchronous means Node.js does not wait for a slow task to finish before moving to the next line of code.
When it sees a slow task like a file read, timer, or database call, it hands that job to the background system and moves on right away.
Once the background work finishes, its callback or Promise result waits in a queue.
The Event Loop constantly checks that queue and runs the finished callbacks on the main thread one by one.

**Key Points:**
- Slow work is offloaded to the operating system or `libuv`'s background threads.
- The main thread stays free to accept new incoming requests without pausing.
- Completed tasks enter queues—Promise callbacks (microtasks) run before timer and I/O callbacks.
- Async does not mean running JS in parallel; it means not blocking the main thread while waiting.

**Example:**
```js
console.log('1. Start');
setTimeout(() => console.log('2. Timer done'), 0);
Promise.resolve().then(() => console.log('3. Promise done'));
console.log('4. End');
// Output: 1. Start -> 4. End -> 3. Promise done -> 2. Timer done
```

**Hindi Summary:**
Node.js slow kaam (jaise file read ya DB call) ko background mein bhej deta hai aur turant next line par badh jata hai.
Kaam poora hone par callback queue mein aata hai aur Event Loop use main thread par run kar deta hai.
