# A1. What is Event Loop in Node.js?

**Interview Answer (Simple):**
The Event Loop is the system in Node.js that lets one single JavaScript thread handle thousands of requests at the same time without getting stuck.
Whenever Node hits a slow task like reading a file, querying a database, or waiting for a timer, it sends that task to the background and moves on to the next line of code.
Once the background task finishes, its callback waits in a queue, and the Event Loop pushes it back onto JavaScript to run when the main thread is free.
Because of this, slow blocking JavaScript code will freeze the whole server, while async I/O stays fast.

**Key Points:**
- Node runs JavaScript on one main thread, and the Event Loop runs inside `libuv`.
- Slow work (files, network, timers) is offloaded; callbacks only run when the call stack is empty.
- Long synchronous loops or heavy math block the Event Loop for every user.
- This makes Node great for I/O-heavy apps (APIs, chat) and weaker for heavy CPU work.

**Example:**
```js
console.log('start');
setTimeout(() => console.log('timeout'), 0);
Promise.resolve().then(() => console.log('promise'));
console.log('end');
// Output: start -> end -> promise -> timeout
```

**Hindi Summary:**
Event Loop wo system hai jo single thread hone ke baad bhi Node.js ko fast aur non-blocking rakhta hai.
Slow kaam (file, DB, timer) background mein bhej diye jaate hain, aur main code khatam hote hi Event Loop unke callbacks ko ek-ek karke chalata hai.
Agar aap koi heavy synchronous loop chala doge, to poora Event Loop ruk jayega.
