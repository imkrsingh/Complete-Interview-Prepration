# A2. Explain Event Loop phases.

**Interview Answer (Simple):**
The Event Loop runs in a continuous cycle made up of 6 ordered phases, where each phase handles a specific type of callback.
The three main phases you deal with daily are Timers (for `setTimeout` and `setInterval`), Poll (the main phase that runs I/O callbacks like file or network responses and waits for new work), and Check (for `setImmediate`).
The other three are Pending Callbacks (for leftover system errors), Idle/Prepare (internal Node setup), and Close Callbacks (for cleanup like `socket.on('close')`).
Between every single phase, Node checks and empties all microtasks (`process.nextTick` first, then Promises) before moving forward.

**Key Points:**
- Order: Timers -> Pending -> Idle/Prepare -> Poll -> Check -> Close.
- Poll is the heart of the loop: it runs I/O callbacks and pauses if nothing else is waiting.
- Microtasks (`nextTick` and Promises) are not a phase; they drain between every phase.
- `setImmediate()` always runs in the Check phase, right after Poll.

**Example:**
```text
[Timers: setTimeout] -> (microtasks) -> [Pending] -> [Idle/Prepare]
  -> [Poll: I/O callbacks] -> (microtasks) -> [Check: setImmediate]
  -> [Close: socket close] -> repeat loop
```

**Hindi Summary:**
Event Loop 6 phases mein ghoomta hai: Timers, Pending, Idle/Prepare, Poll, Check aur Close.
Poll phase sabse important hai kyunki yahin network aur file I/O ke callbacks chalte hain, aur uske turant baad Check phase mein `setImmediate` chalta hai.
Har phase ke beech mein Node pehle `process.nextTick` aur Promises (microtasks) ko poora khatam karta hai.
