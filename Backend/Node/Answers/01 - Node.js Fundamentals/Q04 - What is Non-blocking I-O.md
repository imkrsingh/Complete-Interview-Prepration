# Q4. What is Non-blocking I/O?

**Interview Answer (Simple):**
I/O stands for Input/Output—tasks where our app waits on external things like reading files, querying a database, or calling another API.
Non-blocking I/O means Node.js does not pause the program while waiting for those tasks to complete.
Instead, it starts the task, registers what code should run when the result arrives, and immediately keeps serving other requests.

**Key Points:**
- Blocking code freezes the main thread until the operation finishes (for example, `fs.readFileSync`).
- Non-blocking code runs in the background using callbacks, Promises, or `async/await` (for example, `fs.readFile`).
- Because the thread never sits idle waiting on disk or network, one server handles thousands of users at once.
- Avoid `*Sync` functions inside live API routes because they stall every connected user.

**Example:**
```js
// Non-blocking: 'Next line' runs before the file finishes reading
fs.readFile('data.txt', 'utf8', (err, data) => {
  if (!err) console.log('File ready');
});
console.log('Next line');
```

**Hindi Summary:**
I/O ka matlab file read, database query ya network call hota hai.
Non-blocking I/O mein Node.js inke complete hone ka wait nahi karta, balki aage ka code chalata rehta hai aur result aane par callback run karta hai.
Server routes mein `readFileSync` jaise blocking functions use nahi karne chahiye.
