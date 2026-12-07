# A15. What is EventEmitter?

**Interview Answer (Simple):**
`EventEmitter` is a built-in class in Node's `events` module that lets different parts of your app talk to each other using named events.
Instead of calling functions directly, one part emits an event like `'orderPlaced'` and any registered listeners react to it (the publish–subscribe pattern).
You attach listeners with `.on()` or `.once()`, and trigger them with `.emit()`, which runs those listeners synchronously in the order they were added.
Many core Node features—including Streams, HTTP servers, and network sockets—are built directly on top of `EventEmitter`.

**Key Points:**
- `.on(event, fn)` listens every time; `.once(event, fn)` runs once and removes itself.
- `.emit(event, data)` runs listeners **synchronously** in registration order.
- Special `'error'` rule: emitting `'error'` with no listener crashes the Node process.
- Remember to remove unused listeners (`.off()`) to prevent memory leaks.

**Example:**
```js
const EventEmitter = require('events');
const emitter = new EventEmitter();
emitter.on('orderPlaced', (id) => console.log('Email sent for', id));
emitter.on('error', (err) => console.error('Handled:', err.message));
emitter.emit('orderPlaced', 101);
```

**Hindi Summary:**
`EventEmitter` Node ke `events` module ki class hai jo publish-subscribe pattern deti hai — `.on()` se listener lagao aur `.emit()` se event fire karo.
Listeners registration ke order mein synchronously chalte hain, aur `.once()` sirf ek baar chalta hai.
Dhyan rakho: agar `'error'` event emit hua aur koi listener nahi hai, to Node app crash ho jayega.
