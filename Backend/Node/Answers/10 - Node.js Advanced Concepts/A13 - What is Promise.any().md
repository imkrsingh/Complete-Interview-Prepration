# A13. What is Promise.any()?

**Interview Answer (Simple):**
`Promise.any()` takes an array of Promises and resolves as soon as the first Promise **succeeds**, completely ignoring earlier failures.
Unlike `Promise.race()`, a quick failure won't break it—it keeps waiting for a winner.
It only rejects if **every single** Promise fails, returning an `AggregateError` that holds all the individual error reasons.
This makes it great for redundant setups, like querying a primary server and a backup mirror at the same time and taking whichever healthy response arrives first.

**Key Points:**
- Resolves on the **first fulfilled** Promise (first success, not first failure).
- Rejects only if all Promises fail, throwing an `AggregateError` with an `.errors` array.
- Empty array rejects immediately with `AggregateError`.
- Best for primary + fallback APIs or fastest healthy CDN mirror.

**Example:**
```js
const data = await Promise.any([
  fetchPrimary(),  // fails in 50ms -> ignored
  fetchBackup(),   // succeeds in 120ms -> returned!
]);
```

**Hindi Summary:**
`Promise.any()` sabse pehle **pass** hone wale Promise ka result deta hai — beech mein koi fail ho jaye to ignore kar deta hai.
Ye tabhi fail hota hai jab saare Promises reject ho jayein, aur tab `AggregateError` deta hai.
Primary + backup API ya multiple servers se fastest working response lene ke liye best hai.
