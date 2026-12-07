# A12. What is Promise.race()?

**Interview Answer (Simple):**
`Promise.race()` takes an array of Promises and finishes as soon as the very first Promise settles—whether it succeeds or fails.
Whichever Promise finishes first decides the final result, and the rest are simply ignored.
The most common real-world use is building a request timeout, where you race an API call against a timer that rejects after a few seconds.
Just remember that `Promise.race()` does not cancel the slower Promises; they keep running in the background unless you cancel them with `AbortController`.

**Key Points:**
- Settles as soon as the first Promise either resolves or rejects.
- Classic use case: adding a timeout to slow API or database calls.
- Passing an empty array leaves `Promise.race([])` pending forever.
- Doesn't cancel losing Promises—use `AbortController` if you need real cancellation.

**Example:**
```js
const timeout = new Promise((_, reject) =>
  setTimeout(() => reject(new Error('Timed out')), 3000)
);
const data = await Promise.race([fetchData(), timeout]);
```

**Hindi Summary:**
`Promise.race()` mein jo Promise sabse pehle settle hota hai — chahe success ho ya fail — wahi winner hota hai aur uska result mil jata hai.
Iska sabse common use API calls par timeout lagana hai (API call vs timer).
Dhyan rakho, haarne wale Promises cancel nahi hote, background mein chalte rehte hain.
