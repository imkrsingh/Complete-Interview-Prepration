# A9. What is async/await?

**Interview Answer (Simple):**
`async/await` is a cleaner syntax built on top of Promises that lets you write asynchronous code so it reads like normal top-to-bottom code.
Putting `async` in front of a function guarantees it always returns a Promise, and putting `await` pauses only that function until the Promise finishes—without blocking the Event Loop.
If the awaited Promise fails, it throws an error that you can catch using standard `try/catch` blocks.
Just remember that `await` runs lines one after another, so for independent tasks you should still combine them with `Promise.all()`.

**Key Points:**
- Built on Promises: `async` functions always return a Promise.
- `await` pauses only the current function, leaving the Event Loop free for other requests.
- Use `try/catch` for clean error handling instead of `.then()/.catch()` chains.
- Avoid awaiting independent calls one by one; run them in parallel with `Promise.all()`.

**Example:**
```js
async function loadProfile(id) {
  try {
    return await Promise.all([getUser(id), getPosts(id)]);
  } catch (err) { console.error(err.message); }
}
```

**Hindi Summary:**
`async/await` Promises ko likhne ka aasan tareeka hai jisse async code normal synchronous code jaisa dikhta hai.
`async` function hamesha Promise return karta hai, aur `await` sirf us function ko rokta hai jab tak result na aa jaye — Event Loop block nahi hota.
Errors ke liye `try/catch` use karo, aur independent calls ko `Promise.all()` se ek saath chalao.
